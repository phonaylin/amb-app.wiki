
## Get POIs to display all cities

Frontend: Home page with all cities in display

API: http://localhost:9000/pOIs/

Response:
```
{
  "_embedded": {
    "pOIs": [
      {
        "title": "Yangon",
        "description": "Yangon",
        "map": null,
        "_links": {
          "self": {
            "href": "http://localhost:9000/pOIs/1"
          },
          "pOI": {
            "href": "http://localhost:9000/pOIs/1"
          }
        }
      },
      {
        "title": "Bagan",
        "description": "Bagan",
        "map": null,
        "_links": {
          "self": {
            "href": "http://localhost:9000/pOIs/4"
          },
          "pOI": {
            "href": "http://localhost:9000/pOIs/4"
          }
        }
      },
      {
        "title": "Taunggyi",
        "description": "Taunggyi",
        "map": null,
        "_links": {
          "self": {
            "href": "http://localhost:9000/pOIs/7"
          },
          "pOI": {
            "href": "http://localhost:9000/pOIs/7"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:9000/pOIs"
    },
    "profile": {
      "href": "http://localhost:9000/profile/pOIs"
    },
    "search": {
      "href": "http://localhost:9000/pOIs/search"
    }
  },
  "page": {
    "size": 20,
    "totalElements": 7,
    "totalPages": 1,
    "number": 0
  }
}
```

## Get routes by origin POI

Frontend: `Yangon` routes are to be retrieved by default. And when user clicks `City` tab.

API: http://localhost:9000/busroutes/search/findByOriginPOI?origin=http://localhost:9000/pOIs/1&projection=summary

Response: List of bus routes
```
{
  "_embedded": {
    "busroutes": [
      {
        "fare": "USD100.00",
        "dayOfWeek": 1,
        "originPOI": {
          "title": "Yangon",
          "description": "Yangon",
          "map": null
        },
        "destPOI": {
          "title": "Mandalay",
          "description": "Mandalay",
          "map": null
        },
        "bus": {
          "licenseNumber": "9F/***",
          "capacity": 10,
          "busClass": "Normal",
          "busClassDescription": "Express Bus 2+2",
          "busAmenities": [
            "Aircon",
            "Movie",
            "Towel"
          ]
        },
        "departureTime": "10:59 PM",
        "_links": {
          "self": {
            "href": "http://localhost:9000/busroutes/1"
          },
          "busRoute": {
            "href": "http://localhost:9000/busroutes/1{?projection}",
            "templated": true
          },
          "bus": {
            "href": "http://localhost:9000/busroutes/1/bus"
          },
          "destPOI": {
            "href": "http://localhost:9000/busroutes/1/destPOI"
          },
          "originPOI": {
            "href": "http://localhost:9000/busroutes/1/originPOI"
          }
        }
      },
      {
        "fare": "USD700.00",
        "dayOfWeek": 1,
        "originPOI": {
          "title": "Yangon",
          "description": "Yangon",
          "map": null
        },
        "destPOI": {
          "title": "Mandalay",
          "description": "Mandalay",
          "map": null
        },
        "bus": {
          "licenseNumber": "9F/***",
          "capacity": 10,
          "busClass": "Normal",
          "busClassDescription": "Express Bus 2+2",
          "busAmenities": [
            "Aircon",
            "Movie",
            "Towel"
          ]
        },
        "departureTime": "08:39 PM",
        "_links": {
          "self": {
            "href": "http://localhost:9000/busroutes/4"
          },
          "busRoute": {
            "href": "http://localhost:9000/busroutes/4{?projection}",
            "templated": true
          },
          "bus": {
            "href": "http://localhost:9000/busroutes/4/bus"
          },
          "destPOI": {
            "href": "http://localhost:9000/busroutes/4/destPOI"
          },
          "originPOI": {
            "href": "http://localhost:9000/busroutes/4/originPOI"
          }
        }
      }
    ]
  },
  "_links": {
    "self": {
      "href": "http://localhost:9000/busroutes/search/findByOriginPOI?origin=http://localhost:9000/pOIs/1&projection=summary"
    }
  }
}
```

- Get bus route detail by Id `http://<hostname>:9000/busroutes/<id>?projection=summary`
```
http://52.77.49.9:9000/busroutes/1?projection=summary
```

## Submit order

### Payment Flow
```
UI redirect to --> Paypal
Paypal redirect to our UI URL
UI sends paypal status + order information
Backend verify payment and order
UI shows the order status
```

### Order submission API

API: http://localhost:9000/busorders (POST)

Request:
```
{
	"buyerEmailAddress": "phonaylin@gmail.com",
	"buyerMobileNumber": "82011660",
	"travelDate": "2017-03-20",
    "comment": "Whatever man",
    "orderItems": [
    	{
    		"passengerFirstName": "Nay Lin",
			  "passengerLastName": "Aung",
			  "passengerEmailAddress": "phonaylin@gmail.com",
			  "passengerContactNumber": "+6582011660",
    		"travelDate": "2017-01-01",
    		"ticketNumber" : "aaa"
    	},
    	{
    		"passengerFirstName": "Nay Lin",
			  "passengerLastName": "Aung",
			  "passengerEmailAddress": "phonaylin@gmail.com",
			  "passengerContactNumber": "+6582011660",
    		"travelDate": "2017-01-01",
    		"ticketNumber" : "aaa"
    	}
    ],
	"busRoute": "http://localhost:9000/busroutes/2"
  }
```

Response: 201 created. Order object with Booking ref number and status
```
{
  "buyerEmailAddress": "phonaylin@gmail.com",
  "buyerMobileNumber": "82011660",
  "travelDate": "2017-03-20",
  "comment": "Whatever man",
  "bookingRefId": "P6QVSK",
  "totalPrice": "USD400.00",
  "orderStatus": "Opened",
  "orderItems": [
    {
      "passengerFirstName": "Nay Lin",
      "passengerLastName": "Aung",
      "passengerEmailAddress": "phonaylin@gmail.com",
      "passengerContactNumber": "+6582011660",
      "ticketNumber": "aaa",
      "travelDate": "2017-01-01"
    },
    {
      "passengerFirstName": "Nay Lin",
      "passengerLastName": "Aung",
      "passengerEmailAddress": "phonaylin@gmail.com",
      "passengerContactNumber": "+6582011660",
      "ticketNumber": "aaa",
      "travelDate": "2017-01-01"
    }
  ],
  "_embedded": {
    "busRoute": {
      "fare": "USD200.00",
      "dayOfWeek": 1,
      "originPOI": {
        "title": "Yangon",
        "description": "Yangon",
        "map": null
      },
      "destPOI": {
        "title": "Mandalay",
        "description": "Mandalay",
        "map": null
      },
      "bus": {
        "licenseNumber": "9F/***",
        "capacity": 20,
        "busClass": "First Class",
        "busClassDescription": "Express Bus with large seat 2+1",
        "busAmenities": [
          "Aircon",
          "Towel"
        ]
      },
      "departureTime": "10:59 PM",
      "_links": {
        "self": {
          "href": "http://localhost:9000/busroutes/2{?projection}",
          "templated": true
        },
        "bus": {
          "href": "http://localhost:9000/busroutes/2/bus"
        },
        "destPOI": {
          "href": "http://localhost:9000/busroutes/2/destPOI"
        },
        "originPOI": {
          "href": "http://localhost:9000/busroutes/2/originPOI"
        }
      }
    }
  },
  "_links": {
    "self": {
      "href": "http://localhost:9000/busorders/2"
    },
    "busOrder": {
      "href": "http://localhost:9000/busorders/2"
    },
    "busRoute": {
      "href": "http://localhost:9000/busorders/2/busRoute"
    },
    "customer": {
      "href": "http://localhost:9000/busorders/2/customer"
    }
  }
}
```