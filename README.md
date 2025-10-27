# pressurepad

# Civic AI Assistant 🏙️

**Because officers don't respond to complaints. They respond to public pressure.**

## The Problem

Indian metros don't have Indore's political will. Officers only act when cornered by public scrutiny.

**Filing one complaint does nothing.**  
**Filing 100 complaints publicly, with officer names attached, forces action.**

The issue? That takes hours. So nobody does it.

## The Solution

**30 seconds to create maximum public pressure.**

### You Do:
📸 Take photo **OR** 👥 Click "Me Too" on existing complaint

### AI Does:
- Files complaint on all channels (portal, Twitter, Facebook, RTI)
- Tags responsible officers publicly
- Tracks status and auto-posts updates
- **Thanks officers when fixed ✅**
- **Names officers when ignored ❌**

## How It Works

```mermaid
graph TD
    A[Citizen takes photo of issue] --> B[AI identifies issue + location]
    B --> C[Maps to jurisdiction/officer]
    C --> D[Generates formatted complaint]
    D --> E[Auto-posts EVERYWHERE]
    
    E --> F[Government Portal]
    E --> G[Twitter - tags officials]
    E --> H[Facebook groups]
    E --> I[Public Dashboard]
    E --> J[RTI if needed]
    
    I --> K[Other citizens see complaint]
    K --> L[Click 'Me Too' - duplicates complaint]
    L --> E
    
    F --> M{Status Check}
    G --> M
    
    M -->|Fixed in 3-7 days| N[✅ AUTO-POST THANK YOU]
    M -->|No response Day 7| O[⚠️ AUTO-POST: Officer Name + 7 Days Pending]
    M -->|No response Day 15| P[🚨 AUTO-POST: Officer Name + Escalation]
    M -->|No response Day 30| Q[🔴 AUTO-POST: Officer Name + Media Alert]
    
    N --> R[Public Dashboard: Hall of Fame]
    O --> S[Public Dashboard: Wall of Shame]
    P --> S
    Q --> S
    
    R --> T[Officers compete for recognition]
    S --> U[Officers fear public accountability]
    
    T --> V[Culture Shift: Responsive Governance]
    U --> V
```

## Two-Way Accountability

### When Fixed ✅
```
✅ RESOLVED in 4 days: Pothole on MG Road

Thanks to:
- Ward Engineer: Mr. Rajesh Kumar
- BBMP East Zone team

47 citizens reported. Fast action appreciated!
@BBMPOfficial #ThankYouBBMP
```

### When Ignored ❌
```
🚨 IGNORED 15 DAYS: Pothole on MG Road

Responsible: Ward Engineer Mr. Rajesh Kumar
Status: NO ACTION despite 47 complaints

@BBMPOfficial @BengaluruCommr 
Why is this being ignored?
```

**Result**: Officers want praise, fear shame. Both drive action.

## The Replication Multiplier

**Scenario**: You see a pothole someone already reported  
**Action**: Click "Me Too" (5 seconds)  
**Result**: Your complaint auto-filed everywhere, counter updates

**Impact**:
- 1 complaint = Ignored
- 100 complaints = Impossible to ignore
- Officer's Twitter mentions flood
- Dashboard shows "97 people reported this"
- **Media notices the numbers**

## Public Dashboard

**Everyone Sees**:
- 📍 Map of all issues (color-coded by status)
- 👥 Replication counts
- 👤 Officer names (who's responsible)
- ⏱️ Days pending
- 📊 Ward performance rankings

**Monthly Rankings**:
- 🏆 Hall of Fame: Top 10 responsive officers
- 📉 Wall of Shame: Bottom 10 non-responsive officers

## MVP (2-3 Days)

**Day 1**: 
- Photo upload + AI complaint generation
- BBMP portal submission
- Public dashboard (basic)

**Day 2**: 
- Twitter auto-posting with tags
- "Me Too" replication button
- Officer name mapping (ward-wise)

**Day 3**: 
- Status tracking
- Auto-thank you / auto-accountability posts
- Launch with beta users

**Start**: Bangalore (BBMP) + 3 issue types (potholes, garbage, footpaths)

## What We Need

**Bangalore Locals**:
- [ ] BBMP portal process documentation
- [ ] Ward-wise officer names and handles
- [ ] Twitter handles of officials to tag

**Developers**:
- [ ] Simple web app (photo upload)
- [ ] OpenAI/Claude API integration
- [ ] Twitter API + BBMP portal automation
- [ ] Dashboard with replication feature

## Why This Works

**Psychology**:
- Officers hate public shame more than they hate working
- Officers want recognition for good work
- Peer pressure: "Why is my colleague in Hall of Fame and I'm not?"
- Volume: Can dismiss 1 complaint, can't dismiss 100

**Mechanics**:
- Multi-channel = Can't hide
- Replication = Low effort, high participation
- Auto-posting = Sustained pressure without manual effort
- Public names = Personal accountability

## Success Metrics

**Week 1**: 100 complaints, 500 replications, 10 thank-yous posted  
**Month 1**: Officers respond 2x faster (fear shame, seek praise)  
**Month 3**: Hall of Fame officers getting promotions  
**Year 1**: Other cities replicate the model

## Get Involved

⭐ Star this repo  
🛠️ Contribute (especially Bangalore locals who know the system)  
👥 Be ready to click "Me Too" when it launches

---

**Tech Stack**: Python + FastAPI, React, OpenAI API, Twitter API, Playwright  
**License**: MIT  

