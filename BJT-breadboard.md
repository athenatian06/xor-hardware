**Red**: powering rails and C1, C2, C5 (directly), C3 (1k resistor) \
**Blue**: grounding rails and E4 (directly), E2 and E6 (1k resistor)\
**Purple**: feeding input 1 (black wire) into B1 and B3 (10k resistor)\
**Dark green**: feeding input 2 (white wire) into B2 and B4 (10k resistor)\
**Yellow**: connecting emitters of BJT 1 and 2, so both can influence B5 \
**Black**: connecting E5-->C6, E3-->C4, creating several conditions that current must flow through \
**White**: B6-->10k resistor-->Collector 3, limiting base current and building logic 

Resistor count: \
10k ohms: 6\
1k ohms: 4

Arrangement: Collector (C), Base (B), Emitter (E)
| | | |
| --- | --- | --- |
| | BJT 1 |  |
| | BJT 2 |  |
| Input 1 |       | BJT 5 |
| Input 2 |       | BJT 6 + Indicator LED |
| | BJT 3 |  |
| | BJT 4 |  |


<img width="557" height="627" alt="image" src="https://github.com/user-attachments/assets/a0c4a890-c7a4-42bc-a091-6c6c632a1d3c" />

<img width="776" height="616" alt="image" src="https://github.com/user-attachments/assets/26a9ebbd-f20e-4fd7-8e4f-8b93c893d76a" />
