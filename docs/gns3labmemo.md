# GNS3 2.2.61 與 VMware Workstation 整合暨 802.1Q VLAN Trunk 設定指南

## 環境規格

* **虛擬化平台**：VMware Workstation 17 Pro (`17.6`)
* **宿主機作業系統**：Windows 11 Pro
* **網路模擬器**：GNS3 `2.2.61`
* **Cisco IOU L2 Switch Image**：`x86_64_crb_linux_l2-adventerprisek9-ms.iol`

---

## 一、802.1Q VLAN Trunk 相關設定

### 1. VMware Workstation 建立 LAN Segment

在 VMware Workstation 中建立一個專屬的 LAN Segment，名稱可自訂（本範例使用 `SG-TRUNK`）。

### 2. GNS3 VM 網路與混雜模式 (Promiscuous Mode) 設定

1. 為 **GNS3 VM** 新增一張 vNIC，連接至 LAN Segment `SG-TRUNK`，並記錄其 **MAC Address**（以下假設該網卡在 GNS3 VM 內的介面名稱為 `eth2`）。
2. 關閉 GNS3 VM，使用記事本開啟 `GNS3 VM.vmx` 設定檔，手動加入以下參數以啟用 802.1Q 所需的混雜模式：

   ```ini
   ethernet2.noPromisc = "FALSE"
   ```
3. 啟動 GNS3 VM，進入 Shell 執行以下指令確認 `eth2` 是否已啟用 `PROMISC`：

   ```bash
   ip link show eth2
   ```
4. 若輸出結果未出現 `PROMISC` 字樣，請手動執行以下指令啟用：

   ```bash
   sudo ip link set eth2 promisc on
   ```

### 3. OPNsense VM 設定

1. **LAN 介面**：將 vNIC 連接至 LAN Segment `SG-TRUNK`。
2. **WAN 介面**：與對外上網的有線網卡進行橋接（Bridged）。

   > **提示**：若使用無線網卡，可能受到 VMware Bridged Networking 與無線網路環境的限制；若僅需讓 OPNsense 連接外網，亦可考慮改用 **VMware NAT**。
   >
3. **Web UI 設定**：登入 OPNsense Web UI，依序完成以下設定：

   * 建立 VLAN（**VLAN Parent Interface** 選擇 `LAN (em0)`）
   * 指派網路介面（Assignments）並設定各 VLAN 的 IP Address
   * 設定各 VLAN 網段的 DHCP Server
   * 建立對應的防火牆放行規則（Firewall Rules）

### 4. GNS3 Cloud 與 Cisco IOU L2 Switch 設定

1. 在 GNS3 拓撲畫布中建立一個 **Cloud** 節點，Server 選擇 **GNS3 VM**。
2. 先完成 Cisco IOU L2 Switch 的 VLAN 與 Trunk 設定（參考下方範例），再將 Cloud 的 `eth2` 連接至 Switch 的 `Ethernet0/0`。

#### Cisco Switch 設定範例

```ios
configure terminal

! ============================
! VLAN
! ============================
vlan 10
 name T0
vlan 20
 name T0PAW
vlan 30
 name T1

! ============================
! Tier 0 Management VLAN
! ============================
interface Vlan10
 description Tier 0 Switch Management
 ip address 192.168.10.2 255.255.255.0
 no shutdown

! ============================
! Default Route (to Firewall)
! ============================
ip default-gateway 192.168.10.1

! ============================
! Upstream Trunk to OPNsense
! ============================
interface Ethernet0/0
 description Upstream Trunk to OPNsense
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown

! ============================
! VLAN 10 T0 Access Port
! ============================
interface Ethernet0/1
 description VLAN 10 T0
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown

end
```

#### Cisco Switch 驗收指令

```ios
show interfaces trunk
show vlan brief
show ip interface brief
show ip arp
ping 192.168.10.1
```

---

## 二、將 VMware Workstation VM 引入 GNS3

### 1. 設定 GNS3 自動管理的 VMnet 範圍

1. 開啟 GNS3 選單：**Edit > Preferences**。
2. 點選左側 **VMware**，切換至右側 **Advanced local settings** 頁籤。
3. 設定要讓 GNS3 自動選用的 `vmnet` 範圍（未被勾選的 `vmnet` 將不會被 GNS3 佔用）。

### 2. 匯入 VMware 虛擬機並允許 GNS3 接管網路

1. 前往 **VMware > VMware VMs**，點選右側 **New** 按鈕，依提示將需要的 VM 加入清單。
2. 匯入成功後，點選該 VM 圖示，再點選右側 **Edit**（或 **Network**）按鈕開啟設定視窗。
3. 切換至 **Network** 頁籤，勾選 **`Allow GNS3 to override non custom VMware adapter`**，讓 GNS3 能夠管理該 VM 節點的網路介面。

### 3. 拓撲部署與開機注意事項

* 在 Network Topology 規劃畫面中，從左側裝置列將該 VM 拖曳進畫布成為節點（同一台實體 VM 僅能拉入 **1 個** 節點）。
* 日後要啟動此 VM 時，**必須在 GNS3 Network Topology 規劃畫面上的該 VM 節點按右鍵選擇 `Start` 開機**（切勿直接從 VMware Workstation 介面開機），GNS3 才能正確接管並橋接其網路連線。
