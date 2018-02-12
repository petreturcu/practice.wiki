## JSON DateTime Serialisation Hell
services.AddMvc().AddJsonOptions(opt =>
           {
               opt.SerializerSettings.DateTimeZoneHandling = Newtonsoft.Json.DateTimeZoneHandling.Local;
           });

## LogAllRequestsAndResponsesMiddleware
public class LogAllRequestsAndResponsesMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly IConfigService _configService;
        private readonly ILogger _logger;

        public LogAllRequestsAndResponsesMiddleware(RequestDelegate next, ILogger logger, IConfigService configService)
        {
            _next = next;
            _configService = configService;
            _logger = logger.ForContext<LogAllRequestsAndResponsesMiddleware>();
        }

        public async Task Invoke(HttpContext context)
        {
            if (context.Request.Path.ToString().Contains("swagger") || context.Request.Method == "OPTIONS" || ! await _configService.LogRequestResponseEnabled()) await _next(context);
            else
            {
                using (var loggableResponseStream = new MemoryStream())
                {
                    var originalResponseStream = context.Response.Body;
                    context.Response.Body = loggableResponseStream;

                    try
                    {
                        // Log request
                        _logger.Information(await FormatRequest(context.Request));

                        await _next(context);

                        // Log response
                        _logger.Information(await FormatResponse(loggableResponseStream, context.Response.StatusCode));
                        await loggableResponseStream.CopyToAsync(originalResponseStream);
                    }
                    catch (Exception ex)
                    {
                        // Log error
                        _logger.Error(ExceptionDispatchInfo.Capture(ex).SourceException, ExceptionDispatchInfo.Capture(ex).SourceException.Message);

                        //allows exception handling middleware to deal with things
                        ExceptionDispatchInfo.Capture(ex).Throw();
                    }
                    finally
                    {
                        //Reassign the original stream. If we are re-throwing an exception this is important as the exception handling middleware will need to write to the response stream.
                        context.Response.Body = originalResponseStream;
                    }
                }
            }
        }

        private static async Task<string> FormatRequest(HttpRequest request)
        {
            string bodyAsText = String.Empty;

            request.EnableRewind();
            var body = request.Body;

            var buffer = new byte[Convert.ToInt32(request.ContentLength)];
            await request.Body.ReadAsync(buffer, 0, buffer.Length);
            bodyAsText = Encoding.UTF8.GetString(buffer);

            body.Seek(0, SeekOrigin.Begin);
            request.Body = body;

            var messageObjToLog = new { scheme = request.Scheme, host = request.Host, path = request.Path, headers = request.Headers, queryString = request.Query, requestBody = bodyAsText };

            return JsonConvert.SerializeObject(messageObjToLog);
        }

        private static async Task<string> FormatResponse(Stream loggableResponseStream, int statusCode)
        {
            var buffer = new byte[loggableResponseStream.Length];
            loggableResponseStream.Seek(0, SeekOrigin.Begin);
            await loggableResponseStream.ReadAsync(buffer, 0, buffer.Length);
            loggableResponseStream.Seek(0, SeekOrigin.Begin);

            var messageObjectToLog = new { responseBody = Encoding.UTF8.GetString(buffer.Where(b => b != 0).ToArray()), statusCode = statusCode };

            return JsonConvert.SerializeObject(messageObjectToLog);
        }
    }