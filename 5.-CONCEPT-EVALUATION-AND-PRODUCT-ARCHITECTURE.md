
## Pugh Table

| Design Objectives | Weights | Design 1| Design 2|Design 3| Design 4 |
|-----|---------------|--------|--------|--------|-------|
| Safety| 9 | +| - |+|datum|
| ease of use | 7 | + | 0|+|datum |
| Probability | 4 | + |+|+|datum|
| Reliability| 5 | 0 |-|-|datum|
| Cost| 6 | - |0|0|datum|
| Score(+)|  | 20 |4|20|0|
| Score(-)|  | 6 |14|10|0|
| Total|  | 14 |-10|10|0|

### JUSTIFICATION FOR SCORE
| Design no.| Objective | score allocated | Justification for score |
|-----|---------------|--------|--------|
| 1 |safety | +9 | The cam and linkage mechanism provides controlled drumstick motion with limited travel. Since servo motors move predictably, the chances of sudden impacts or failure are low.|
|   |Ease of use | +7 | The bot can be operated easily using buttons, and the LCD shows the selected tune. Once a tune is chosen, the system runs automatically|
|   |Portability | +4 | The design is compact and uses lightweight components like servos and a small base frame, making it easy to carry.|
|   |Reliability | 0 | The mechanism is fairly simple, but moving parts like cams and linkages may wear slightly over time, so reliability is considered moderate.|
|   |Cost | -6 | This design uses components like servo motors, an ESP32, and an LCD module, which slightly increases the overall cost.
| 2 |safety | -9 | The crank-slider mechanism creates continuous up-and-down motion, which may produce higher forces and vibrations, making it slightly less safe.|
|   |Ease of use | 0 | The controls are simple, but the mechanical setup may require occasional adjustments, so it is considered moderately easy to use.|
|   |Portability | +4 | The mechanism can be built on a compact base and does not require very large components, making it portable.|
|   |Reliability | -5 | The slider joint experiences friction during repeated motion, which may cause wear or alignment issues over time.|
|   |Cost | 0 |The design mainly uses simple mechanical parts and a motor, so the cost remains moderate. |
| 3 |safety | +9 | The belt and pulley system provides smooth motion and reduces sudden impacts during operation.|
|   |Ease of use | +9 | Once assembled, the system runs smoothly and requires very little user interaction.|
|   |Portability | +4 | The components are lightweight and can be mounted on a small base, making the system easy to carry.|
|   |Reliability | -5 | Belts may slip or loosen over time, which can affect the consistency of the drum movement.|
|   |Cost | 0 |Belts and pulleys are inexpensive, but the additional mechanical parts keep the overall cost moderate. |
| 4 |safety | 0 | The belt and pulley system provides smooth motion and reduces sudden impacts during operation.|
|   |Ease of use | 0 | datum|
|   |Portability | 0 |datum|
|   |Reliability | 0 | datum|
|   |Cost | 0 |datum |