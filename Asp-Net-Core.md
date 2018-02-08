# JSON DateTime Serialisation Hell
`services.AddMvc().AddJsonOptions(opt =>
           {
               opt.SerializerSettings.DateTimeZoneHandling = Newtonsoft.Json.DateTimeZoneHandling.Local;
           });`