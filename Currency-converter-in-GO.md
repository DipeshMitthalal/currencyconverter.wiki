``Welcome to the currencyconverter wiki!

You can download and run the go file using command $goapp serve 
Please set GOPATH and GOROOT. 
It will be hosted on localhost:8080
Also an extra dependency apart from standard packages github.com/clbanning/mxj

This is a basic webservice. If given more time test cases can be added and can also be ported as REST API if required

Test cases:

    $ curl 'http://currencyconverter-1106.appspot.com/convert?amount=0&currency=SEK1'
    Amount is incorrect

    $ curl 'http://currencyconverter-1106.appspot.com/convert?amount=10&currency=SE'
    Invalid Currency Input or Currency is missing

    $ curl 'http://currencyconverter-1106.appspot.com/convert?amount=100&currency=SEK'
{"Amount":"100","Currency":"SEK","Converted":{"AUD":16.66,"BGN":20.76,"BRL":47.55,"CAD":15.76,"CHF":11.56,"CNY":76.35,"CZK":287.34,"DKK":79.18,"EUR":10.62,"GBP":7.76,"HKD":93.07,"HRK":80.9,"HUF":3302.5,"IDR":163490,"ILS":46.29,"INR":782.08,"JPY":1438.2,"KRW":13639,"MXN":199.22,"MYR":51.44,"NOK":98.44,"NZD":17.73,"PHP":558.8,"PLN":45.48,"RON":47.02,"RUB":751.03,"SGD":16.71,"THB":427.43,"TRY":34.69,"USD":12.01,"ZAR":162.42}}

