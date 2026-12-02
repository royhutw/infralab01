```mermaid
%%{init: {
  'flowchart': {
    'curve': 'basis',
    'nodeSpacing': 35,
    'rankSpacing': 55
  }
}}%%
flowchart TD
    Internet((Internet)):::internet

    subgraph Cloud[Cloud]
        direction LR
        Microsoft365([Microsoft 365]):::cloudItem
        Cloudflare([Cloudflare]):::cloudItem
    end

    subgraph MyOrg[MyOrg]
        direction TB
        Firewall[Firewall]:::network
        CoreSwitch[Core Switch]:::network

        subgraph AccessLayer[PAW & Bastion]
            direction LR
            subgraph PAWGroup[PAW]
                direction TB
                Tier0PAW[Tier 0 PAW]:::paw
                Tier1PAW[Tier 1 PAW]:::paw
            end
            subgraph BastionGroup[Bastion]
                direction TB
                Tier0PAWBZ[Tier 0 PAW Bastion]:::bastion
                Tier1PAWBZ[Tier 1 PAW Bastion]:::bastion
            end
        end

        subgraph ServerLayer[Server Tiers]
            direction LR
            subgraph Tier0[Tier 0]
                Tier0Server[Tier 0 Servers]:::tier0
            end
            subgraph Tier1[Tier 1]
                Tier1Server[Tier 1 Servers]:::tier1
            end
        end

        %% 強制上下分層，避免同層擠在一起
        Firewall ---|"Trunk"| CoreSwitch
        CoreSwitch ~~~ AccessLayer
        AccessLayer ~~~ ServerLayer
    end

    Internet --- Cloud
    Internet --- Firewall

    %% PAW 與 Bastion 連線
    Tier0PAW ---|"VLAN 0 PAW"| CoreSwitch
    Tier1PAW ---|"VLAN 1 PAW"| CoreSwitch
    Tier0PAWBZ ---|"VLAN 0 Bastion"| CoreSwitch
    Tier1PAWBZ ---|"VLAN 1 Bastion"| CoreSwitch

    %% Server Tier 連線
    Tier0 ---|"VLAN Tier 0"| CoreSwitch
    Tier1 ---|"VLAN Tier 1"| CoreSwitch

    %% 樣式定義
    classDef internet fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A
    classDef cloudItem fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#0F172A
    classDef network fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    classDef paw fill:#EDE9FE,stroke:#7C3AED,stroke-width:1.5px,color:#0F172A
    classDef bastion fill:#FCE7F3,stroke:#DB2777,stroke-width:1.5px,color:#0F172A
    classDef tier0 fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#0F172A
    classDef tier1 fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
```
