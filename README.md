# Google Cloud - Regional Application Load Balancer HTTP

## Step-01: Introduction
In this guide, we will learn:
- **Pre-requisite**: Create Zonal Managed Instance Groups (complete the Zonal MIG tutorial first)
- Create Regional Application Load Balancer - HTTP
- Configure proxy-only subnet
- Create firewall rules for load balancer proxies
- Distribute traffic within a single region across multiple zones

**Why are we doing this?**  
Regional Application Load Balancer provides:
- **Regional scope**: Load balancing within a single region (not global)
- **Multi-zone HA**: Distributes traffic across zones in the region
- **Lower latency**: Keeps traffic within the region
- **Cost optimization**: No cross-region data transfer charges
- **Data residency**: Keep traffic in specific region for compliance
- **Lower cost**: Regional LB is cheaper than Global LB
- **Simpler architecture**: For applications serving a single region

**Regional vs Global Load Balancer:**

| Regional LB | Global LB |
|-------------|-----------|
| Single region | Multi-region worldwide |
| Lower cost | Higher cost |
| Regional health checks | Global health checks |
| Zonal MIGs as backends | Regional MIGs as backends |
| Data stays in region | Cross-region routing |
| Used for regional apps | Used for global apps |

**When to use Regional LB:**
- ✅ Application serves users in one region
- ✅ Data residency requirements
- ✅ Cost optimization priority
- ✅ No need for global distribution
- ✅ Lower complexity preferred

---

## Step-02: Pre-requisite - Reserve Proxy-Only Subnet

**What we do:**

**Using Web Console:**
- Go to VPC Networks → vpc3-custom → SUBNETS → ADD SUBNET
- **Name:** lb-subnet-proxyonly-us-central1
- **Description:** lb-subnet-proxyonly-us-central1
- **Region:** us-central1
- **Purpose:** Regional Managed Proxy
- **Role:** Active
- **IPv4 Range:** 10.129.0.0/23
- Click on **ADD**

**Using CLI:**
```bash
# Set Project
gcloud config set project ania-levelup

# Create proxy-only subnet for Regional Load Balancer
gcloud compute networks subnets create lb-subnet-proxyonly-us-central1 \
    --purpose=REGIONAL_MANAGED_PROXY \
    --role=ACTIVE \
    --region=us-central1 \
    --network=vpc3-custom \
    --range=10.129.0.0/23

# Verify subnet creation
gcloud compute networks subnets list --network=vpc3-custom
gcloud compute networks subnets describe lb-subnet-proxyonly-us-central1 --region=us-central1
```

**Why are we doing this?**  
The proxy-only subnet is CRITICAL for Regional Load Balancers:

**What is a proxy-only subnet?**
- **Special purpose subnet**: Used exclusively by load balancer proxies
- **No VM instances**: Cannot be used for regular VMs
- **Regional scope**: One per region where you have Regional LB
- **IP range**: 10.129.0.0/23 provides 512 IP addresses
- **Required**: Regional LB will NOT work without this subnet

**How it works:**
```
Internet → Regional LB Frontend (34.x.x.x)
           ↓
    Load Balancer Proxies
    (uses proxy-only subnet: 10.129.0.0/23)
           ↓
    Backend VMs in us-central1-subnet
    (10.135.0.0/20)
```

**Why a separate subnet?**
- Isolates LB proxy traffic from backend traffic
- Allows specific firewall rules for LB proxies
- Security best practice (separation of concerns)
- Google manages the proxy instances

**IP Range: 10.129.0.0/23**
- Provides 512 IPs (510 usable)
- Must not overlap with other subnets
- Must be large enough for LB proxy instances
- /23 is recommended minimum size

**Purpose: REGIONAL_MANAGED_PROXY**
- Special subnet type for LB proxies
- Cannot be changed after creation
- Different from regular subnets
- Managed entirely by Google

**Without this subnet:**
- ❌ Regional LB creation fails
- ❌ Error: "Proxy-only subnet not found"
- ❌ Cannot distribute traffic to backends

**With this subnet:**
- ✅ Regional LB can create proxy instances
- ✅ Traffic flows through load balancer
- ✅ Backends receive load-balanced traffic

---

## Step-03: Pre-requisite - Create Firewall Rule for Proxy-Only Subnet

**What we do:**
```bash
# Firewall Rule: Allow connections from Proxy-Only Subnet to backends
gcloud compute firewall-rules create vpc3-custom-allow-proxy-only-subnet \
    --network=vpc3-custom \
    --action=ALLOW \
    --direction=INGRESS \
    --source-ranges=10.129.0.0/23 \
    --rules=tcp:80,tcp:443,tcp:8080

# Verify firewall rule creation
gcloud compute firewall-rules list --filter="network:vpc3-custom"
gcloud compute firewall-rules describe vpc3-custom-allow-proxy-only-subnet
```

**Why are we doing this?**  
This firewall rule allows load balancer proxies to reach your backends:

**Traffic flow without this rule:**
```
User → LB Frontend → LB Proxy (10.129.x.x)
                      ↓
                   ❌ BLOCKED by firewall
                      ↓
                Backend VMs (10.135.x.x)
```

**Traffic flow with this rule:**
```
User → LB Frontend → LB Proxy (10.129.x.x)
                      ↓
                   ✅ ALLOWED by firewall
                      ↓
                Backend VMs (10.135.x.x)
```

**Rule configuration explained:**

**Source ranges: 10.129.0.0/23**
- Matches the proxy-only subnet
- Only LB proxies can use these IPs
- Provides security (only LB can reach backends on these ports)

**Allowed ports:**
- **tcp:80** - HTTP traffic
- **tcp:443** - HTTPS traffic (for future HTTPS configuration)
- **tcp:8080** - Alternative HTTP port (optional)

**Direction: INGRESS**
- Traffic coming TO the backends
- From LB proxies to VM instances

**Why these specific ports?**
- Port 80: HTTP web traffic (what we're using)
- Port 443: HTTPS encrypted traffic (best practice for production)
- Port 8080: Common alternative HTTP port

**Security consideration:**
This rule only allows traffic from the proxy-only subnet, NOT from the entire internet. This means:
- ✅ Only load balancer can reach backends
- ✅ Direct internet access to backends blocked (unless other rules allow)
- ✅ Additional layer of security
- ✅ Backends are "behind" the load balancer

**Critical for Regional LB:**
Without this rule:
- ❌ LB proxies cannot reach backends
- ❌ Health checks fail
- ❌ All backends marked unhealthy
- ❌ No traffic can flow
- ❌ Application is inaccessible

With this rule:
- ✅ LB proxies can forward traffic
- ✅ Health checks succeed
- ✅ Backends receive traffic
- ✅ Application works correctly

---

## Step-04: Pre-requisite - Create Regional Health Check - HTTP

**What we do:**
```bash
# Create Regional HTTP Health Check
gcloud compute health-checks create http regional-http-health-check \
    --port=80 \
    --region=us-central1 

# Verify health check creation
gcloud compute health-checks list
gcloud compute health-checks describe regional-http-health-check --region=us-central1
```

**Why are we doing this?**  
Regional health checks are required for Regional Load Balancers:

**HTTP vs TCP health checks:**
- **TCP health check**: Just checks if port is open (we used this for ZMIGs)
- **HTTP health check**: Checks for HTTP 200 OK response (more thorough)

**Why HTTP for load balancers?**
- More accurate health detection
- Verifies application is actually responding
- Can check specific URLs
- Better for web applications

**How HTTP health check works:**
1. Health check sends HTTP GET request to port 80
2. If response is HTTP 200 OK → HEALTHY
3. If response is 404, 500, or timeout → UNHEALTHY
4. Unhealthy instances removed from load balancer rotation

**Regional vs Global health checks:**
| Regional | Global |
|----------|--------|
| us-central1 only | Available everywhere |
| Regional LB | Global LB |
| Lower latency | Higher latency |
| Regional MIGs/ZMIGs | Regional MIGs |

**Health check configuration (defaults):**
- **Port**: 80 (HTTP)
- **Check interval**: 5 seconds (how often to check)
- **Timeout**: 5 seconds (wait time for response)
- **Unhealthy threshold**: 2 consecutive failures
- **Healthy threshold**: 2 consecutive successes

**Important:** This health check is separate from the one we created for ZMIGs. Regional LB requires its own health check attached to the backend service.

---

## Step-05: Create Regional Application Load Balancer - HTTP

### Step-05-01: Initial Configuration

**What we do:**

**Using Web Console:**
- Go to Network Services → Load Balancing → CREATE LOAD BALANCER
- **Select Application Load Balancer (HTTP/S):** START CONFIGURATION
- **Internet facing or internal only:** From Internet to my VMs or serverless services
- **Global or Regional:** Regional external Application Load Balancer
- Click on **CONTINUE**
- **Load Balancer name:** regional-lb-external-http
- **Region:** us-central1
- **Network:** vpc3-custom

**Why are we doing this?**  
We're configuring a regional load balancer:

**Key settings:**
- **Regional**: Operates only in us-central1 region
- **External**: Accessible from internet
- **HTTP/S**: Layer 7 load balancing
- **Network**: Uses vpc3-custom with our configured subnets

**Regional LB architecture:**
```
Region: us-central1
├─ Frontend (external IP)
├─ LB Proxies (proxy-only subnet)
└─ Backends
   ├─ zmig-us-1 (zone a)
   └─ zmig-us-2 (zone c)
```

---

### Step-05-02: Frontend Configuration

**What we do:**

**Using Web Console:**
- Click on **ADD FRONTEND IP AND PORT**
- **Name:** frontend-http
- **Description:** frontend-http
- **Protocol:** HTTP
- **IP Version:** IPv4
- **IP Address:** Create new → Name: regional-lb-ip1 → Reserve as **EXTERNAL STATIC IP**
- **Port:** 80
- Click on **DONE**

**Why are we doing this?**  
Frontend configuration defines how users access the load balancer:

**Static IP benefits:**
- Permanent IP for your application
- Configure DNS A records
- IP persists even if LB is deleted
- Can be moved to another LB if needed

**Regional static IP:**
- Tied to us-central1 region
- Cannot be used in other regions
- Lower cost than global IP
- Example: 34.x.x.x (Google public IP range)

**Port 80 (HTTP):**
- Standard web port
- Use HTTPS (443) in production
- HTTP used here for simplicity

---

### Step-05-03: Backend Configuration

**What we do:**

**Using Web Console:**
- Click on **CREATE A BACKEND SERVICE**
- **Name:** regional-mybackend-svc1
- **Description:** regional-mybackend-svc1
- **Backend type:** Instance Group
- **Protocol:** HTTP
- **Named Port:** webserver80 (auto-populated when backend is selected)
- **Timeout:** 30

**BACKENDS - Add first backend:**
- Click **ADD BACKEND**
- **Instance Group:** zmig-us-1
- **Port Numbers:** 80
- REST ALL LEAVE TO DEFAULTS
- Click on **DONE**

**BACKENDS - Add second backend:**
- Click **ADD BACKEND**
- **Instance Group:** zmig-us-2
- **Port Numbers:** 80
- REST ALL LEAVE TO DEFAULTS
- Click on **DONE**

**Additional Settings:**
- **Health Check:** Select regional-http-health-check
- **Security:**
  - **Cloud Armor backend security policy:** NONE
- Click on **CREATE**

**Why are we doing this?**  
Backend configuration connects the load balancer to your ZMIGs:

**Two backends (zmig-us-1 + zmig-us-2):**
- **Multi-zone coverage**: Instances in zones a and c
- **High availability**: If one zone fails, other continues
- **Load distribution**: Traffic spread across zones

**Named port: webserver80**
- References port configuration on ZMIGs
- Tells LB which port to use
- Must match ZMIG configuration

**Health check: regional-http-health-check**
- Monitors backend health
- Removes unhealthy instances
- Only sends traffic to healthy instances
- Critical for reliability

**How traffic flows:**
```
User Request
    ↓
Frontend IP (34.x.x.x:80)
    ↓
LB Proxy (10.129.x.x)
    ↓
Backend Service (regional-mybackend-svc1)
    ↓
    ├─→ zmig-us-1 (zone a) → Instance 1, Instance 2
    └─→ zmig-us-2 (zone c) → Instance 1, Instance 2
```

**Load balancing algorithm:**
- Distributes requests across healthy backends
- Considers backend capacity
- Zone-aware (prefers instances in same zone as proxy when possible)
- Session affinity optional

---

### Step-05-04: Routing Rules

**What we do:**

**Using Web Console:**
- **Mode:** Simple host and path rule
- REST ALL LEAVE TO DEFAULTS

**Why are we doing this?**  
Routing rules determine traffic distribution:

**Simple host and path rule:**
- All traffic → regional-mybackend-svc1
- No URL-based routing
- Appropriate for simple applications

**Advanced routing (not used here):**
- Route /api/* to api-backend
- Route /images/* to image-backend
- Route different domains to different backends

---

### Step-05-05: Review and Finalize

**What we do:**

**Using Web Console:**
- Review all settings:
  - Name: regional-lb-external-http
  - Region: us-central1
  - Network: vpc3-custom
  - Frontend: HTTP on port 80 with static IP
  - Backend: Two ZMIGs (zmig-us-1, zmig-us-2)
  - Health check: regional-http-health-check
  - Routing: Simple mode
- Click on **CREATE**

**Why are we doing this?**  
Final review ensures all components are correctly configured:

**Creation process (takes 3-5 minutes):**
1. Static IP is allocated (regional)
2. Frontend listener is configured
3. LB proxy instances created in proxy-only subnet
4. Backend service created
5. Health checks activated
6. Routing rules propagated
7. Load balancer becomes operational

**What happens behind the scenes:**
- Google creates proxy VMs in 10.129.0.0/23 subnet
- Proxies start health checking backends
- Routing tables updated
- Frontend starts accepting traffic

---

## Step-06: Verify Load Balancer

**What we do:**

**Using Web Console:**
- Go to Network Services → Load Balancing → regional-lb-external-http
- Review the Tabs:
  - **LOAD BALANCERS**: Overview and configuration
  - **BACKENDS**: Backend service and instance groups
  - **FRONTENDS**: Frontend IP and port configuration

**Using CLI:**
```bash
# Set Project
gcloud config set project ania-levelup

# List all regional load balancers
gcloud compute forwarding-rules list --filter="region:us-central1"

# Describe the frontend (forwarding rule)
gcloud compute forwarding-rules describe frontend-http --region=us-central1

# Get the load balancer IP address
LB_IP=$(gcloud compute forwarding-rules describe frontend-http \
    --region=us-central1 \
    --format="get(IPAddress)")
echo "Regional Load Balancer IP: $LB_IP"

# Describe the backend service
gcloud compute backend-services describe regional-mybackend-svc1 --region=us-central1

# Check backend health status
gcloud compute backend-services get-health regional-mybackend-svc1 --region=us-central1

# List URL maps (routing configuration)
gcloud compute url-maps list --filter="region:us-central1"
gcloud compute url-maps describe regional-lb-external-http --region=us-central1

# Verify proxy-only subnet
gcloud compute networks subnets describe lb-subnet-proxyonly-us-central1 --region=us-central1

# Check firewall rules
gcloud compute firewall-rules list --filter="network:vpc3-custom"
```

**Why are we doing this?**  
Comprehensive verification ensures everything is working:

**Expected health status:**
```bash
backend: https://www.googleapis.com/compute/v1/projects/ania-levelup/zones/us-central1-a/instanceGroups/zmig-us-1
status:
  healthStatus:
  - healthState: HEALTHY
    instance: [...]
  - healthState: HEALTHY
    instance: [...]

backend: https://www.googleapis.com/compute/v1/projects/ania-levelup/zones/us-central1-c/instanceGroups/zmig-us-2
status:
  healthStatus:
  - healthState: HEALTHY
    instance: [...]
  - healthState: HEALTHY
    instance: [...]
```

**All 4 instances should show HEALTHY status.**

**If instances are UNHEALTHY:**
- Check firewall rule for proxy-only subnet (10.129.0.0/23)
- Verify nginx is running on instances
- Check health check configuration
- Wait 5-10 minutes for health checks to stabilize

---

## Step-07: Access Application Using LB IP

**What we do:**

**Important Note:** WAIT FOR 3 to 5 minutes before load balancer is fully operational. This allows:
- LB proxy instances to start
- Health checks to complete
- Routing tables to update

```bash
# Get the regional load balancer IP address
LB_IP=$(gcloud compute forwarding-rules describe frontend-http \
    --region=us-central1 \
    --format="get(IPAddress)")

echo "Regional Load Balancer IP: $LB_IP"
echo "Access URL: http://$LB_IP"

# Test using curl
curl http://$LB_IP

# Test multiple times to see load balancing in action
for i in {1..10}; do
    echo "=== Request $i ==="
    curl -s http://$LB_IP | grep -E "(Hostname|IP Address|Kolejne demo)"
    echo ""
    sleep 1
done

# Check which zone is responding more
for i in {1..20}; do
    curl -s http://$LB_IP | grep "Hostname"
done | sort | uniq -c
```

**Using Browser:**
- Navigate to: `http://<LB_IP>`
- Example: `http://34.172.45.123`
- Refresh multiple times

**Why are we doing this?**  
This test confirms the Regional LB is working:

**Expected results:**
- ✅ Pink background page loads
- ✅ "Kolejne demo za nami - Pozdrawiam Ania"
- ✅ Different hostnames on refresh (zmig-us-1 or zmig-us-2)
- ✅ Internal IPs from 10.135.x.x range
- ✅ Traffic distributed between zones

**Load balancing behavior:**
```
Request 1 → zmig-us-1-xxxx (zone a)
Request 2 → zmig-us-2-yyyy (zone c)
Request 3 → zmig-us-1-zzzz (zone a)
Request 4 → zmig-us-2-wwww (zone c)
```

**What you're observing:**
- Load balancer distributes traffic across both ZMIGs
- Each ZMIG has 2 instances
- Total 4 backends receiving traffic
- Traffic stays within us-central1 region

**Zone distribution:**
- Roughly 50% traffic to zone a (zmig-us-1)
- Roughly 50% traffic to zone c (zmig-us-2)
- May not be exactly even due to:
  - Instance health
  - Connection reuse
  - Load balancing algorithm

---

## Step-08: Advanced Testing (Optional)

**What we do:**
```bash
# Test from within the region
INSTANCE_NAME=$(gcloud compute instances list \
    --filter="name~'zmig-us-1-.*'" \
    --format="value(name)" \
    --limit=1)

gcloud compute ssh $INSTANCE_NAME --zone=us-central1-a

# Once connected:
LB_IP="<YOUR_LB_IP>"
for i in {1..10}; do
    curl -s http://$LB_IP | grep "Hostname"
done
exit

# Simulate zone failure
echo "=== Simulating zone failure ===" 
gcloud compute instance-groups managed resize zmig-us-1 \
    --size=0 \
    --zone=us-central1-a

# Wait 2-3 minutes, then test
echo "All traffic should now go to zmig-us-2 in zone c"
for i in {1..10}; do
    curl -s http://$LB_IP | grep "Hostname"
done

# Restore zone a
gcloud compute instance-groups managed resize zmig-us-1 \
    --size=2 \
    --zone=us-central1-a

# Wait for instances to become healthy, then verify balanced traffic again
```

**Why are we doing this?**  
Advanced testing demonstrates:
- **Automatic failover**: When zone fails, traffic routes to healthy zone
- **Self-healing**: No manual intervention needed
- **Resilience**: Application remains available during zone failure

---

## Step-09: Clean Up Resources

**What we do:**

**Using Web Console:**
- Go to Network Services → Load Balancing
- Select regional-lb-external-http
- Click **DELETE**
- Confirm deletion

**Using CLI:**
```bash
# Set Project
gcloud config set project ania-levelup

# 1. Delete the URL map (routing configuration)
gcloud compute url-maps delete regional-lb-external-http \
    --region=us-central1 \
    --quiet

# 2. Delete the target HTTP proxy
gcloud compute target-http-proxies delete regional-lb-external-http-target-proxy \
    --region=us-central1 \
    --quiet

# 3. Delete the forwarding rule (frontend)
gcloud compute forwarding-rules delete frontend-http \
    --region=us-central1 \
    --quiet

# 4. Delete the backend service
gcloud compute backend-services delete regional-mybackend-svc1 \
    --region=us-central1 \
    --quiet

# 5. (Optional) Delete the regional static IP
gcloud compute addresses delete regional-lb-ip1 \
    --region=us-central1 \
    --quiet

# Verify deletion
echo "=== Verifying Load Balancer Deletion ==="
gcloud compute forwarding-rules list --region=us-central1
gcloud compute backend-services list --region=us-central1
gcloud compute url-maps list --region=us-central1
```

**Why are we doing this?**  
Cleanup prevents unnecessary costs:

**Order matters:**
1. URL map first (depends on backend service)
2. Target proxy (depends on URL map)
3. Forwarding rule (depends on target proxy)
4. Backend service (independent)
5. Static IP (optional - can be kept)

**Cost implications:**
- **Forwarding rules**: ~$18/month (cheaper than global)
- **Static IP**: ~$7/month if unused
- **Backend services**: No charge
- **Proxy instances**: Included in forwarding rule cost

**What NOT to delete (yet):**
- ZMIGs (zmig-us-1, zmig-us-2)
- Instance template
- Health checks
- Proxy-only subnet
- Firewall rules
- VPC and subnets

---

## Step-10: Complete Infrastructure Cleanup (Optional)

If you want to delete all Regional LB infrastructure:

```bash
# Set Project
gcloud config set project ania-levelup

# 1. Delete Regional Load Balancer (if not already done)
gcloud compute url-maps delete regional-lb-external-http --region=us-central1 --quiet 2>/dev/null
gcloud compute target-http-proxies delete regional-lb-external-http-target-proxy --region=us-central1 --quiet 2>/dev/null
gcloud compute forwarding-rules delete frontend-http --region=us-central1 --quiet 2>/dev/null
gcloud compute backend-services delete regional-mybackend-svc1 --region=us-central1 --quiet 2>/dev/null
gcloud compute addresses delete regional-lb-ip1 --region=us-central1 --quiet 2>/dev/null

# 2. Delete Zonal MIGs
gcloud compute instance-groups managed delete zmig-us-1 --zone=us-central1-a --quiet
gcloud compute instance-groups managed delete zmig-us-2 --zone=us-central1-c --quiet

# 3. Delete Instance Template
gcloud compute instance-templates delete it-rlbdemo-us-central1 --quiet

# 4. Delete Regional Health Checks
gcloud compute health-checks delete regional-tcp-health-check --region=us-central1 --quiet
gcloud compute health-checks delete regional-http-health-check --region=us-central1 --quiet

# 5. Delete Proxy-Only Subnet
gcloud compute networks subnets delete lb-subnet-proxyonly-us-central1 --region=us-central1 --quiet

# 6. Delete Firewall Rule for Proxy-Only Subnet
gcloud compute firewall-rules delete vpc3-custom-allow-proxy-only-subnet --quiet

# 7. (Keep or delete other infrastructure as needed)
# Uncomment if you want to delete everything:
# gcloud compute networks subnets delete us-central1-subnet --region=us-central1 --quiet
# gcloud compute firewall-rules delete vpc3-custom-allow-icmp --quiet
# gcloud compute firewall-rules delete vpc3-custom-allow-ssh --quiet
# gcloud compute firewall-rules delete vpc3-custom-allow-custom --quiet
# gcloud compute firewall-rules delete vpc3-custom-allow-health-check --quiet
# gcloud compute networks delete vpc3-custom --quiet

# Final verification
echo "=== Final Verification ==="
gcloud compute forwarding-rules list
gcloud compute backend-services list
gcloud compute instance-groups managed list
gcloud compute instances list
```

---

## Summary

In this tutorial, you learned:
- **Regional Load Balancer**: Load balancing within a single region
- **Proxy-Only Subnet**: Special subnet for load balancer proxies
- **Zonal MIGs as Backends**: Using ZMIGs instead of Regional MIGs
- **Regional Health Checks**: HTTP-based health monitoring
- **Multi-Zone HA**: Distributing traffic across zones in a region
- **Firewall Rules**: Allowing proxy-to-backend communication

**Key Concepts:**

| Component | Purpose | Benefit |
|-----------|---------|---------|
| **Regional LB** | Load balance in one region | Lower cost, data residency |
| **Proxy-Only Subnet** | LB proxy instances | Required for Regional LB |
| **Zonal MIGs** | Backend instance groups | Fine-grained zone control |
| **Regional Health Check** | Monitor backend health | Auto-healing and reliability |
| **Firewall Rules** | Allow proxy traffic | Enable LB-to-backend communication |

**Architecture Achieved:**

```
                Internet
                    ↓
        Regional LB Frontend (34.x.x.x:80)
                    ↓
        LB Proxies (10.129.0.0/23)
                    ↓
        Backend Service (regional-mybackend-svc1)
                    ↓
        ┌───────────┴───────────┐
        ↓                       ↓
    zmig-us-1               zmig-us-2
    (zone a)                (zone c)
    2 instances             2 instances
```

**Regional vs Global LB Comparison:**

| Feature | Regional LB | Global LB |
|---------|-------------|-----------|
| **Scope** | Single region | Worldwide |
| **Cost** | Lower | Higher |
| **IP Type** | Regional static | Global anycast |
| **Backends** | Zonal/Regional MIGs | Regional MIGs |
| **Health Checks** | Regional | Global |
| **Latency** | Lower (in-region) | Higher (cross-region) |
| **Data Transfer** | No cross-region charges | Cross-region charges |
| **Use Case** | Regional apps | Global apps |
| **Proxy Subnet** | Required | Not required |

**Benefits Demonstrated:**

✅ **Regional scope**: All traffic stays in us-central1  
✅ **Multi-zone HA**: Distributes across zones a and c  
✅ **Lower cost**: Cheaper than Global LB  
✅ **Data residency**: Keeps data in specific region  
✅ **Auto-healing**: Unhealthy instances automatically removed  
✅ **Zone failover**: Automatic routing to healthy zone  

**Production Best Practices:**

1. **Use HTTPS in production:**
   - Obtain SSL certificate
   - Configure HTTPS frontend (port 443)
   - Redirect HTTP to HTTPS

2. **Right-size proxy-only subnet:**
   - Minimum /23 (512 IPs)
   - Larger for high-traffic applications
   - Cannot be resized after creation

3. **Configure appropriate timeouts:**
   - Backend timeout: Match application needs
   - Health check interval: Balance responsiveness vs overhead

4. **Monitor and alert:**
   - Track backend health
   - Monitor request rates
   - Set up alerts for failures

5. **Use Cloud Armor (optional):**
   - DDoS protection
   - WAF rules
   - Rate limiting

**When to Use Regional LB:**

✅ **Good fit:**
- Application serves users in one region
- Data residency requirements
- Cost optimization priority
- Lower complexity preferred
- No global distribution needed

❌ **Not ideal:**
- Users spread globally
- Need automatic geographic routing
- Multi-region failover required
- Global anycast IP needed

**Key Takeaway:** Regional Application Load Balancer provides cost-effective, low-latency load balancing within a single region. It requires a proxy-only subnet and works with Zonal MIGs to distribute traffic across multiple zones for high availability. It's ideal for applications serving users in a specific geographic region with data residency or cost optimization requirements.
