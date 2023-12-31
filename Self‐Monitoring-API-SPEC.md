
<br><br><br>

# Records → 시간 기록 관련 API

> records의 특정 자원을 선택하기 위해서 *id 값을 사용하는 것*이 아닌,
> *date, hour, min*을 통해 선택한다. 


**POST /records**
- Request Body
```
  {
	  "date": "2023-12-01",
	  "hour": "22",        // 22시  (00 - 23)
	  "time_block": "3",   // 30분 - 40분 (1 - 5)
	  "category": "공부",
	  "action": "API 설계",
	  "period_block": "12"   // 120분 동안 진행
  }
```

<br><br>


  **PUT /records ? data =... & hour =... & time-block =... & period_block=...** 
  - query string
	- data = "2023-12-01"
	- hour = 20    //조회 시작 지점 시간 (20시)
	- time-block = 3    //조회 시작 지점 분 (30분)
	- period-block = 12    //얼마나 조회 할 지
- Request Body
```
  {
	  "category": "식사",
	  "action": "아침",
  }
```

<br><br>

**GET /records ? data =... & hour =... & time-block =... & period_block=...** 
- query string
	- data = "2023-12-01"
	- hour = 20    //조회 시작 지점 시간 (20시)
	- time_block = 3    //조회 시작 지점 분 (30분)
	- period_block = 12    //얼마나 조회 할 지

- **Response** Body
```
  {
	  "period_block_num":"12"
	  "data_block_num": "12",
	  "black_block_num": "0",
	  
	  "records": [
		  {
			  "id": 1,
			  "date": "2023-12-01",
			  "hour": "20"
			  "time_block":"3"
			  "category": "공부"
			  "action": "API 설계"
		  },
		  {
			  "id": 2,
			  "date": "2023-12-01",
			  "hour": "20"
			  "time_block":"4"
			  "category": "공부"
			  "action": "API 설계"
		  },
		  ....
		  ....
		  {
			  "id": "10",
			  "date": "2023-12-01",
			  "hour": "22"
			  "time_block":"1"
			  "category": "공부"
			  "action": "API 설계"
		  }
	  ]
  }
```

<br><br>

**DELETE /records ? data =... & hour =... & time-block =... & period_block=...** **
- query string
	- data = "2023-12-01"
	- hour = 20    //조회 시작 지점 시간 (20시)
	- time-block = 3    //조회 시작 지점 분 (30분)
	- period-block = 12    //얼마나 조회 할 지

<br><br><br>

# Report → 통계 관련 API


**GET /reports/daily  ? data =...**
- query string
	- data = "2023-12-01"

- Response Body
```
  {
	  "data" : "2023-12-01"
	  "category_num" : "3",
	  "report": [
		  {
			  "category": "공부",
			  "total_time": "420m",
			  "action_num": "2"
			  "action_details": [
				  {
					  "action": "Gradle Study",
					  "action_total_time": "120m"
					  "time_details": [
						  {
							  "start":"17h 20m",
							  "period":"30m"
						  },
						  {
							  "start":"18h 10m",
							  "period":"60m"
						  }
					  ]
				  },
				  {
					  "action": "API 설계",
					  "action_total_time": "300m"
					  "time_details": [
						  {
							  "start":"19h 20m",
							  "period":"100m"
						  },
						  {
							  "start":"21h 00m",
							  "period":"200m"
						  }
					  ]
				  }
			  ]
		  },
		  {
			  "category": "수면",
			  "total_time": "600m",
			  "action_num": "2"
			  "action_details": [
				  {
					  "action": "수면",
					  "action_total_time": "500m"
					  "time_details": [
						  {
							  "start":"00h 20m",
							  "period":"500m"
						  }
					  ]
				  },
				  {
					  "action": "낮잠",
					  "total_time": "100m"
					  "time_details": [
						  {
							  "start":"13h 20m",
							  "period":"100m"
						  }
					  ]
				  }
			  ]
		  },
	  ]
  }
```

<br><br>

**GET /reports/weekly  ? data =...**


- query string
	- data = "2023-12-01"

- Response Body
```
  {
	  "first_data": "2023-11-25"
	  "last_data" : "2023-12-01"
	  "category_nums": "12"
	  "report" : [
		  {
			  "category" : "공부"
			  "total_time" : "1400m"
			  "mean_time" : "200m"
			  "daily_detail": [
				  {
					  "data" : "2023-11-25",
					  "total_time" : "400m"
				  },
				  {
					  "data" : "2023-11-26",
					  "total_time" : "210m"
				  },
				  {
					  "data" : "2023-11-27",
					  "total_time" : "350m"
				  },
				  ...
				  ...
				  {
					  "data" : "2023-12-01",
					  "total_time" : "100m"
				  }
			  ]
		  },
		  {
			  "category" : "수면"
			  "total_time" : "3000m"
			  "mean_time" : "500m"
			  "daily_detail": [
				  {
					  "data" : "2023-11-25",
					  "total_time" : "600m"
				  },
				  {
					  "data" : "2023-11-26",
					  "total_time" : "510m"
				  },
				  ...
				  ...
				  {
					  "data" : "2023-12-01",
					  "total_time" : "700m"
				  }
			  ]
		  },
	  ]
  }
```

<br><br><br>

# Categories → 카테고리 관련 API

**POST /categories**

Request Body
```
{
	"category":"카테고리 이름"
}
```


<br><br>

**GET /categories**

Response Body
```
{
	"categories_num": "10"
	"categories" : [
		{
			"id": "1",
			"category": "공부",
		},
		{
			"id": "2",
			"category": "수면",
		},
		...
		...
		{
			"id": "10",
			"category": "식사",
		},
		
	]

}
```

<br><br>

**GET /categories/_:id_**
- query string
	- last_date="2023-12-07"
	- day="7"

Response Body
```
{
	"category_name": "공부",
	"first_date": "2023-12-01",
	"last_date": "2023-12-07",
	"total_time": "2000m"
	"mean_time": "300m"
	"time_record": {
		"period": "7"
		"daily_totla_time": [100, 200, 150, 600, 100, 200] 
	}
	"actions" : {
		"actions_num": "3",
		"actions_list": [
			"Gradle",
			"api 설계",
			"컨트롤러 만들기"
		]
	}
}
```
<br><br>

**PATCH /categories/ _:id_**
- Path Variable
	- *:id*

Request Body
```
{
	"category": "새로운 카테고리 이름"
}
```


<br><br>

**DELETE /categories/ _:id_**



<br><br><br>

# User → 회원 관리 관련 API

**POST /users**
- Request Body
```
  {
     email:
     name: 
     password:
  }
```


<br><br>

 **POST /login**
 - Request Body
```
  {
     email:
     password:
  }
```
 

