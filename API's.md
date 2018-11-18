API's disponíveis na aplicação:

* Listar cidades que a API OpenWheather suporta: 
```
POST /api/city/search
Exemplo de input:     
{
//Expressão á ser buscada, nome da cidade.
    "q": "",
    "page": 1,
    "size": 10
}

Exemplo de Output:

{
    "data": [
        {
            "id": null,
            "cityId": 3385122,
            "name": "Viana",
            "country": "BR"
        },
        {
            "id": null,
            "cityId": 3387266,
            "name": "Solanea",
            "country": "BR"
        },
        {
            "id": null,
            "cityId": 3447473,
            "name": "Sobradinho",
            "country": "BR"
        }
    ],
    "errors": []
}
```

* Criar cidade: 
```
POST /api/city/create
Exemplo de input:     
{
	"cityId": 2947559,
	"name": "Blumenberg",
	"country": "DE"
}
```

* Listar cidades cadastradas: 
```
POST /api/city/my/search
Exemplo de input:     
{
//Expressão á ser buscada, nome da cidade.
    "q": "",
    "page": 1,
    "size": 10
}
```

* Buscar precisão do tempo dos últimos 5 dias:
```
GET /api/forecast/detail/{id da cidade}
Exemplo de output:     
{
    "data": [
        {
            "cityName": "Gorkhā",
            "maxTemperature": 11.8,
            "minTemperature": 4.4,
            "temperatureDescription": "Chuva leve",
            "temperatureIcon": "13d",
            "type": "RAIN_1",
            "date": "2018-11-18"
        },
        {
            "cityName": "Gorkhā",
            "maxTemperature": 12.75,
            "minTemperature": 2.14,
            "temperatureDescription": "Chuva leve",
            "temperatureIcon": "13d",
            "type": "RAIN_1",
            "date": "2018-11-17"
        },
        {
            "cityName": "Gorkhā",
            "maxTemperature": 13.67,
            "minTemperature": 1.38,
            "temperatureDescription": "Céu claro ",
            "temperatureIcon": "01d",
            "type": "CLEAR",
            "date": "2018-11-16"
        },
        {
            "cityName": "Gorkhā",
            "maxTemperature": 13.64,
            "minTemperature": 3.07,
            "temperatureDescription": "Céu claro ",
            "temperatureIcon": "01d",
            "type": "CLEAR",
            "date": "2018-11-15"
        }
    ],
    "errors": []
}
```