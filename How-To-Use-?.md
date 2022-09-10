# 🪐 Docs / Examples:
## 🎰 Mandatory Configs 

* [x] Make Sure You Have All These Mandatory Configs, API Will Not Work Without it
```
API_URL - ACCESS_TOKEN - REFRESH_TOKEN - ID - PASSWORD
```
* [x] You Can Get it From:
<div align="center">
<a href="https://t.me/EgyBestAPIBot"><img src="https://img.shields.io/badge/@EgyBestAPIBot-FFFF00?style=flat&logo=telegram&logoColor=white?logoWidth=100"></a>

<div align="left">

# /dls:

<details>
<summary><b> Extract Download and Stream Links With Full Info</b></summary>

### Arguments:
|  args  | required |  Note |
|--------|----------|------|
|  v     |  False   | 1-2 Return As list 3-4 As Dict, Default 1 |
|  url   |  True    | Episode or Movie link |

### Example:
```py
import requests
                 
TOKEN = "abcd123"
API = "http://0.1.2.3"
MOVIE_URL = "https://www.egybest.org/movie/top-gun-maverick-2022"       
HEADERS = {'Authorization': 'Bearer ' + TOKEN, 'Accept': 'application/json', 'Content-Type': 'application/json'}
PARAMS = {"url": MOVIE_URL, "v": 2}                      
URL = API +  "/dls"

response = requests.get(URL, headers=HEADERS, params=PARAMS)

print(response.status_code)
print(response.json())
```
<a href="https://github.com/AmineSoukara/EgyBest-Api/blob/main/examples/dls_v1.json"><img src="https://img.shields.io/badge/Output–V1-01DF01?style=flat&logo=json&logoColor=black"></a>
<a href="https://github.com/AmineSoukara/EgyBest-Api/blob/main/examples/dls_v2.json"><img src="https://img.shields.io/badge/Output–V2-01DF01?style=flat&logo=json&logoColor=black"></a>
<a href="https://github.com/AmineSoukara/EgyBest-Api/blob/main/examples/dls_v3.json"><img src="https://img.shields.io/badge/Output–V3-01DF01?style=flat&logo=json&logoColor=black"></a>
<a href="https://github.com/AmineSoukara/EgyBest-Api/blob/main/examples/dls_v4.json"><img src="https://img.shields.io/badge/Output–V4-01DF01?style=flat&logo=json&logoColor=black"></a>

</details>
