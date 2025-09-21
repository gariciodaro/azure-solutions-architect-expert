# Notes
+ For example, your company might use a single Azure account for your business and separate subscriptions for development, marketing, and sales departments. 
+ ![imge1-azure-sample-org](imge1-azure-sample-org.png)

+ `az interactive`. Closer IDE experience.
+ datacenters (rags) are grouped on Azure Regions. Data center in the same region, whose resources are physically separated (power supply, network) 

## Azure Region & Availability Zone Structure

```mermaid
graph TB
    subgraph "Azure Region (e.g., East US)"
        subgraph "Availability Zone 1"
            DC1[📍 Datacenter A]
            DC2[📍 Datacenter B]
            PWR1[⚡ Independent Power Grid]
            NET1[🌐 Independent Network]
            COOL1[❄️ Independent Cooling]
        end
        
        subgraph "Availability Zone 2"
            DC3[📍 Datacenter C]
            DC4[📍 Datacenter D]
            PWR2[⚡ Independent Power Grid]
            NET2[🌐 Independent Network]
            COOL2[❄️ Independent Cooling]
        end
        
        subgraph "Availability Zone 3"
            DC5[📍 Datacenter E]
            PWR3[⚡ Independent Power Grid]
            NET3[🌐 Independent Network]
            COOL3[❄️ Independent Cooling]
        end
    end
    
    DC1 -->|If this fails| DC3
    DC2 -->|Backup available| DC4
    DC3 -->|If this fails| DC5
    

```

**Key Points:**
- **Datacenters** are the actual physical buildings with servers
- **Availability Zones** are logical groupings of one or more datacenters
- Each zone has completely separate power, cooling, and networking
- If one entire zone fails, your apps keep running in other zones
- Zones are physically separated (miles apart) within the same region


+ https://infrastructuremap.microsoft.com/

+ To ensure resiliency, a minimum of three separate availability zones are present in all availability zone-enabled regions. However, not all Azure Regions currently support availability zones.

## Azure Services & Availability Zones

```mermaid
graph TD
    AZ[Availability Zones]
    
    AZ --> Zonal[Zonal Services<br/>You pin to specific zone]
    AZ --> ZR[Zone-Redundant Services<br/>Azure replicates automatically]
    AZ --> NR[Non-Regional Services<br/>Always available globally]
    
    Zonal --> VM[Virtual Machines]
    Zonal --> Disk[Managed Disks]
    Zonal --> IP[IP Addresses]
    
    ZR --> ZRS[Zone-Redundant Storage]
    ZR --> SQL[SQL Database]
    ZR --> LB[Load Balancer]
    
    NR --> DNS[DNS]
    NR --> CDN[Content Delivery Network]
    NR --> Auth[Authentication]
```

**Categories:**
- **Zonal services:** You choose the zone (VMs, disks, IPs)
- **Zone-redundant services:** Azure replicates across zones (storage, SQL, load balancer)
- **Non-regional services:** Always available globally (DNS, CDN, authentication)

+ There is also "Region pairs"

+ For example, if you’re setting up a temporary dev environment, grouping all the resources together means you can deprovision all of the associated resources at once by deleting the resource group. If you’re provisioning compute resources that will need three different access schemas, it may be best to group resources based on the access schema, and then assign access at the resource group level.

## Azure Account & Subscriptions Structure

```mermaid
graph TD
    Account[Azure Account<br/>👤 Organization/User]
    
    Account --> Dev[Dev Subscription<br/>💜 Development Environment]
    Account --> Test[Test Subscription<br/>💚 Testing Environment]
    Account --> Prod[Production Subscription<br/>🧡 Production Environment]
    
    Dev --> DevRG1[Resource Group 1<br/>Web Apps]
    Dev --> DevRG2[Resource Group 2<br/>Databases]
    
    Test --> TestRG1[Resource Group 1<br/>Web Apps]
    Test --> TestRG2[Resource Group 2<br/>Databases]
    
    Prod --> ProdRG1[Resource Group 1<br/>Web Apps]
    Prod --> ProdRG2[Resource Group 2<br/>Databases]
    
    DevRG1 --> DevRes1[VM, Storage, Network]
    TestRG1 --> TestRes1[VM, Storage, Network]
    ProdRG1 --> ProdRes1[VM, Storage, Network]
    

```

## Azure subscriptions
+ In Azure, subscriptions are a unit of management, billing, and scale. Similar to how resource groups are a way to logically organize resources, subscriptions allow you to logically organize your resource groups and facilitate billing.

## Subscription Boundaries & Use Cases

```mermaid
graph TD
    Account[Azure Account<br/>Microsoft Entra ID Identity]
    
    Account --> Sub1[Subscription 1<br/>💰 Billing Boundary]
    Account --> Sub2[Subscription 2<br/>🔒 Access Control Boundary]
    Account --> Sub3[Subscription 3<br/>🌍 Environment Separation]
    
    Sub1 --> Bill1[Separate Billing<br/>Development Costs]
    Sub2 --> Access1[Different Policies<br/>IT Department Full Access]
    Sub3 --> Env1[Production Environment<br/>Compliance Isolation]
    
    Sub1 --> Bill2[Cost Management<br/>Department Tracking]
    Sub2 --> Access2[Lower-Cost Resources<br/>Team Restrictions]
    Sub3 --> Env2[Development Environment<br/>Testing Isolation]
```

## Azure Management Groups Hierarchy

```mermaid
graph TD
    Root[Root Management Group<br/>🏢 Tenant Root]
    
    Root --> Corp[Corporate<br/>📋 Company Policies]
    Root --> IT[IT Department<br/>🔧 Technical Governance]
    
    Corp --> Prod[Production<br/>🎯 US West Region Only]
    Corp --> NonProd[Non-Production<br/>🧪 Development & Testing]
    
    IT --> Security[Security<br/>🛡️ Security Policies]
    IT --> Compliance[Compliance<br/>📊 Audit Requirements]
    
    Prod --> ProdSub1[Production Sub 1<br/>Web Applications]
    Prod --> ProdSub2[Production Sub 2<br/>Databases]
    
    NonProd --> DevSub[Development Sub<br/>Dev Environment]
    NonProd --> TestSub[Test Sub<br/>Test Environment]
    
    Security --> SecSub[Security Sub<br/>Security Tools]
    
    ProdSub1 --> ProdRG1[Resource Groups<br/>Resources inherit policies]
    DevSub --> DevRG1[Resource Groups<br/>Resources inherit policies]
    

```

**Key Management Group Benefits:**
- **Policy Inheritance:** Policies flow down from management groups to subscriptions to resources
- **Access Control:** One RBAC assignment at management group level applies to all children
- **Governance at Scale:** Manage multiple subscriptions with unified policies
- **Organizational Structure:** Mirror your company's organizational hierarchy

