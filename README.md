# KachowVision
> license plate scanner for bolivian license plate

![kachowvision cover](https://user-cdn.hackclub-assets.com/01a0fcb0-a924-775d-9704-682bb4e0d222/Captura_de_pantalla_2026-10-02_a_las_8.55.32_a._m..png)

## how it was made
This project was made using [python](https://www.python.org/) and (opencv)[https://opencv.org/]

## how to install the project 
### install
```
pip install kachowvision==0.1.0
```
### verify the instalation 
```
python -m pip show kachowvision
```
it should give you back some info about the package if it does you are ok.

## how to use it
theres 2 ways to use it the first one is:
1. use it in python 
```
from kachowvision import analyze_plate

result = analyze_plate("image.jpg")
print(result)
```

2. use it in the terminal
```
kachowvision image.jpg
```

as an output it should give you something like this:
```
{
  "license_number": "5463GBG",
  "vehicle_type": "combustion",
  "is_electric": false,
  "department_letter": "S",
  "department_name": "Santa Cruz",
  "analysis_time_seconds": 0.8421
}
```

made by [senes.dev](senes.dev)
