```mermaid
flowchart TD
A([Start]) --> B[/Input grade1/]
B --> C[/Input grade2/]
C --> D[/Input grade3/]
D --> E[average = (grade1+grade2+grade3)/3]
E --> F[/Display average/]
F --> G([End])