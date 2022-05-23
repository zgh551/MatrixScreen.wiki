# 1. Create Project Step
## 1.1. Create project
`$ idf.py create-project MatricScreen`

## 1.2. Create component
` $ idf.py create-component -C path_comp name_comp`
this project include component as follow:
* sensors
1. hdc1080
2. ccs811
* peripherals
1. gpio and interrupt
2. i2c
* display
1. ws2812b rgb led

***

# 2. Build Project
## 2.1.  Set the Target Chip
`$ idf.py set-target esp32`

## 2.2. Configure Menu
` $ idf.py menuconfig`

## 2.3.  Build Project
` $ idf.py build`

## 2.4. Flash binary
`$ idf.py -p PORT [-b BAUD] flash`
