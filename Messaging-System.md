_The hand uses 3 Arduino Boards that communicate with each other over UART._

## Connection
The boards are connected in a "ring" such that

| Board:Pin | ⟶ | Board.Pin |
| --------: |:-:| --------- |
| UI.TX     | ⟶ | SENSOR.RX |
| SENSOR.TX | ⟶ | MOTOR.RX  |
| MOTOR.TX  | ⟶ | UI.RX     |

## Code

## Messages


