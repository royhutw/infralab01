```mermaid
%%{init: {
  'flowchart': {
    'curve': 'basis',
    'nodeSpacing': 40,
    'rankSpacing': 60
  }
}}%%
flowchart TB
    Internet((Internet)):::internet

    subgraph Cloud[Cloud]
        direction LR
        Microsoft365([Microsoft 365]):::cloudItem
        Cloudflare([Cloudflare]):::cloudItem
    end

    subgraph MyOrg[MyOrg]
        direction TB

        %% 核心網路骨幹
        Firewall[Firewall]:::network
        CoreSwitch[Core Switch]:::network
        EdgeSwitch[Edge Switch]:::network

        %% Core Switch 下游:管理層 + 伺服器層
        subgraph AdminAccessLayer[PAW & Bastion]
            direction LR
            subgraph PAWGroup[PAW]
                direction TB
                Tier0PAW["Tier 0 PAW<br/>(VLAN 0 PAW)"]:::paw
                Tier1PAW["Tier 1 PAW<br/>(VLAN 1 PAW)"]:::paw
            end
            subgraph BastionGroup[Bastion]
                direction TB
                Tier0PAWBZ["Tier 0 PAW Bastion<br/>(VLAN 0 Bastion)"]:::bastion
                Tier1PAWBZ["Tier 1 PAW Bastion<br/>(VLAN 1 Bastion)"]:::bastion
            end
        end

        subgraph ServerLayer[Server Tiers]
            direction LR
            subgraph Tier0[Tier 0]
                Tier0Server["Tier 0 Servers<br/>(VLAN Tier 0)"]:::tier0
            end
            subgraph Tier1[Tier 1]
                Tier1Server["Tier 1 Servers<br/>(VLAN Tier 1)"]:::tier1
            end
        end

        %% Edge Switch 下游:終端設備
        subgraph ClientLayer[Clients]
            direction TB
            subgraph MABClients[MAB]
                direction LR
                WiFiAP["WiFi APs<br/>(VLAN WiFiAP)"]:::mab
                Printer["Printers<br/>(VLAN Printer)"]:::mab
                IoT["IoTs<br/>(VLAN IoT)"]:::mab
                IPPhone["IP Phones<br/>(VLAN IPPhone)"]:::mab
                Registration["Pre-staged Computer Account<br/>(VLAN Registration)"]:::mab
            end
            subgraph dot1xClients[802.1X]
                direction LR
                Machine["Machine Auth<br/>(VLAN Machine)"]:::dot1x
                IT["IT<br/>(VLAN IT)"]:::dot1x
                Department["Departments<br/>(VLAN Department)"]:::dot1x
            end
            subgraph SpecialClients[Guest & Fail-secure]
                direction LR
                Guest["Guests<br/>(VLAN Guest)"]:::captiveportal
                Critical["Critical Fail-secure<br/>(VLAN Critical)"]:::failsecure
            end
            MABClients ~~~ dot1xClients
            dot1xClients ~~~ SpecialClients
        end

        %% 主幹:Firewall → Core → Edge
        Firewall ---|"Trunk"| CoreSwitch
        CoreSwitch ---|"Trunk"| EdgeSwitch

        %% Core Switch 連接管理層與伺服器層(以群組為單位連線)
        CoreSwitch --- AdminAccessLayer
        CoreSwitch --- ServerLayer

        %% Edge Switch 連接所有終端
        EdgeSwitch --- ClientLayer
    end

    Internet --- Cloud
    Internet --- Firewall

    %% 樣式定義
    classDef internet fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0F172A
    classDef cloudItem fill:#F0F9FF,stroke:#38BDF8,stroke-width:1.5px,color:#0F172A
    classDef network fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#0F172A
    classDef paw fill:#EDE9FE,stroke:#7C3AED,stroke-width:1.5px,color:#0F172A
    classDef bastion fill:#FCE7F3,stroke:#DB2777,stroke-width:1.5px,color:#0F172A
    classDef tier0 fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#0F172A
    classDef tier1 fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef mab fill:#FEF9C3,stroke:#CA8A04,stroke-width:1.5px,color:#0F172A
    classDef dot1x fill:#E0E7FF,stroke:#4F46E5,stroke-width:1.5px,color:#0F172A
    classDef captiveportal fill:#FFEDD5,stroke:#EA580C,stroke-width:1.5px,color:#0F172A
    classDef failsecure fill:#FEE2E2,stroke:#DC2626,stroke-width:1.5px,color:#0F172A
```
