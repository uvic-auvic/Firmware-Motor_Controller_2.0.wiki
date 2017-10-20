Welcome to the Motor_Controller_2.0 wiki!

|Command|Argument|Done?|Full Name|Function|Example|Returns|
|---|---|---|---|---|---|---|
|MxF|0-255 (0b)|Yes|Motor x Forward|Go Forward 0-1000 on the throttle input|M5F2\n|	
|MxR|0-255 (0b)|Yes|Motor x Reverse|Go Reserve 0-1000 on the throttle input|M3Rt\n	
|STP|N/A|No return yet|Stop All|Stop all the motors regardless of anything|STP\n|ACK\r\n|
|SMx|N/A|No return yet|Stop x|Stop motor x|SM2\n|ACK\r\n|
|RVx|N/A|Yes|Revolutions on motor x|Revolutions per second on motor x measured by the system|RV2\n|##\r\n|
| RVA | N/A | Yes | Revolution per second on all motors  | Revoultions per second on all motors given sequentially (same as: RV1, RV2, RV3)  | RVA\n | (##)(##)(##)\r\n |
| PWx | 0-255 (0b)  | No | Pulse Width Modulate x | Set drive PWM dutycycle (Recommended to use MxF or MxR)                           | PW3d\n   |   |
| CLx  | N\A         | No             | Calibrate motor x                    | Calibrates motor driver x                                                         | CL3\n    | GOOD\r\n              |
| RID | N\A         | Yes            | Return ID                            | Returns the systems ID identifying what it is                                     | RID\n    | Motor Controller\r\n  |
| TMP       | N/A         | Yes            | Return Temperature                   | Returns the reading from the temperature sensor                                   |          | ##                    |
