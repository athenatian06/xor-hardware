**Red**: powering rails, inverter leg 14, and pull-up on P-S1, P-S3 \
**Blue**: grounding rails, inverter leg 7, and pull-down on N-S2, N-S4 \
**White**: connect P-D2, P-D4, N-D1, N-D3 to output node and indicator light (via resistor) \
**Purple**: connecting top sources to the drain of the gate immediately below it - creating series paths for AND logic. both paths must be activated to turn the gates on\
**Dark green**: feeding input A into P-G1, N-G1, inverter input, and A*\
**Light green**: feeding input B into P-G4, N-G2, inverter input, and B* \
**Black Jumper**: Input 1, denoted as A \
**White Jumper**: Input 2, denoted as B 

Resistor: 1k, for LED protection 

Code: P-D2 = PMOS-Drain2, bottom left PMOS (middle of the board)

Arrangement: 
| | | | |
| --- | --- | --- | --- |
| Input A | PMOS 1 (pull-up) | PMOS 3 (pull-up) |  |
| Inverted A* | PMOS 2 (output) | PMOS 4 (output) | Indicator LED |
| Input B | NMOS 1 (output) | NMOS 3 (output) | Output Node |
| Inverted B* | NMOS 2 (pull-down)| NMOS 4 (pull-down) | |

<img width="612" height="678" alt="image" src="https://github.com/user-attachments/assets/ee2e05a5-63dd-43b6-ae22-d5a163fda7b8" />

<img width="757" height="536" alt="image" src="https://github.com/user-attachments/assets/6001584b-5fb1-4213-9a5d-32f26c3e30fd" />
