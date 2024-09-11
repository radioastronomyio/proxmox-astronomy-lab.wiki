Below are some of the current infrastructure diagrams using Mermaid charts. These are created via Claude.ai using templates developed with various LLMs.

## Network Capacity (Speed and Ports) Diagram

The mini lab is built on 2.5G and 10G, with all of the nodes being on dual 2.5G LACP links, and both the NAS and the AI worker node connecting with LACP 10G links.

```mermaid
graph TD
    subgraph "AI Home Lab, Mini Cluster"
        subgraph Legend
            L1[10G SFP+ Connection]
            L2[2.5G Connection]
            L3[LACP Connection]
            style L1 stroke:#ff0000,stroke-width:2px
            style L2 stroke:#00ff00,stroke-width:2px
            style L3 stroke:#0000ff,stroke-width:2px,stroke-dasharray: 5 5
        end

        SW1[labswitch01<br>Sodola SL-SWTG3C12F<br>12 x 10G SFP+]
        SW2[labswitch02<br>Sodola SL-SWTGW2216AS<br>16 x 2.5G, 2 x 10G SFP+]

        subgraph Nodes
            N1[node01]
            N2[node02]
            N3[node03]
            N4[node04]
        end

        NAS[nas01]

        %% Connections
        SW1 -- "P01-ten01<br>P02-ten02" --> NAS
        SW1 -- "P03-ten01<br>P04-ten02" --> N4
        SW1 -. "P11,P12 LACP" .- SW2

        SW2 -. "P01,P02 LACP" .-> N1
        SW2 -. "P03,P04 LACP" .-> N2
        SW2 -. "P05,P06 LACP" .-> N3
        SW2 -. "P07,P08 LACP" .-> N4
        SW2 -. "P17,P18 LACP" .-> SW1

        %% Layout
        linkStyle default stroke-width:2px
        classDef default fill:#e6e6e6,stroke:#333,stroke-width:2px
        classDef switch fill:#d4af37,stroke:#333,stroke-width:3px
        classDef node fill:#228b22,stroke:#333,stroke-width:2px,color:#ffffff
        classDef nas fill:#4682b4,stroke:#333,stroke-width:2px,color:#ffffff
        class SW1,SW2 switch
        class N1,N2,N3,N4 node
        class NAS nas

        %% Overall style
        style AI Home Lab, Mini Cluster fill:#ffffff,stroke:#333,stroke-width:4px
    end

    %% Adjust diagram orientation
    direction LR
```