Odrive GUI.exe  https://github.com/odriverobotics/ODrive/releases/tag/gui-0.0.1-beta3

                https://blog.csdn.net/gjy_skyblue/article/details/113858731

Chạy OdriveGUI dính lỗi: 1. pip install install flask-socketio==5.2.0 flask_cors python-engineio python-socketio

                           Trước khi chạy lệnh 1 cài: pip install flask==2.2  và
                                                        pip install werkzeug==2.2.2
------------------------------------------

Để chạy được ipython trong odrivetool.bat phải edit lại file odrive.bat 
@echo off
python -m IPython  "%~dp0\odrivetool" -- %*
-----------------------------------------
Lệnh để biết error code:

dump_errors(odrv0)
-------------

Lệnh để chạy 1 vòng :

odrv0.axis0.controller.input_pos = 1

----------------------------------------
Motor của IAI trong trượt 30cm là 4 polepaired

Encoder: incremental; 800 cpr ABZ

Dây encoder: trắng 0V

             trắng đỏ sọc  VPS  (chập với OV - dây trắng)

             đen 5V

             Cam EnA

             Nâu EnB

             Lục EnZ

             Lơ  EnA đảo

             Đỏ  EnZ đảo

             Vàng EnB đảo (không chắc do bị tuột label)

----------------------------------

Jack Encoder của Odrive Mini:

             1 Tím OV

             2 Vàng A

             3 Đen B

             4 Lục Z

             5 Đỏ 5V 

----------------------------------- 

Dây GPIO của Odrive Mini

              1 Đen GPIO_1

              2 vàng GPIO_2  
       
              3 Lục GPIO_3
              
              4 Tím GPIO4
              
              5 Trắng 5V

              6 Đỏ GND 

