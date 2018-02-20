API Supports Adding A new source for conversion irrespective of the nature of source .

## Configuring new Source  
Implementation must inherit 

 `public interface IXeService`
    `{`
        `ConversionServiceResponse Convert(ConversionServiceRequest Request);`
    `}`

## code snippet to  ServiceRegister 


            `var YahooSourceName = typeof(ExchangeInterfaceYahoo).FullName;`
            `var sourceYahoo = sourceManager.GetSourceByName(YahooSourceName);`
            `if (sourceYahoo == null)`
            `{`
                `sourceManager.AddSource(new XeGatewaySource()`
                `{`
                    `Active = true,`
                    `AdditionalParms = "",`
                    `Endpoint = "",`
                    `Name = YahooSourceName`
                `});`

            `}`
            `ServiceLocator.AddService((IXeService)Activator.CreateInstance(typeof(ExchangeInterfaceOanda)));`
   


## Updating Source

![updae](https://github.com/paritoshr/XeGateway/blob/master/Update.jpg)