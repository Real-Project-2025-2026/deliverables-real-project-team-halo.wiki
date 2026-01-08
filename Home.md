# Final Report: Halo
### Checkout the product demo here: https://www.dropbox.com/scl/fi/c9wd40qxp3ty5hekrrd91/Halo-Demo.mov?rlkey=vfjckqykkbob7idwx80r4mnn8&st=qc9ezbi4&dl=0
<img width="960" height="540" alt="Title Slide-3" src="https://github.com/user-attachments/assets/678b04e8-b187-4282-9df9-5aa197cdb50b" />



## 1. Executive Summary (Florian)
Halo is a proactive mobile safety application that supports people in everyday urban situations where they *feel* unsafe — even if a city is statistically considered safe. The project focuses on the gap between **objective safety** (infrastructure, police presence, crime data) and **subjective insecurity**, which strongly influences behavior, freedom of movement, and quality of life.

---

### Problem (What we observed)
Many urban residents — especially **women and young people** — experience insecurity in routine situations such as:
- walking home alone at night
- commuting early/late
- waiting at public transport stops
- moving through unfamiliar or poorly lit areas

A key issue is that most existing safety solutions are **reactive**: they only help once a user already feels threatened and require **manual activation in stressful moments**. In real life, fear, uncertainty, or distraction can make this manual “triggering” unrealistic.

---

### Solution (What Halo does differently)
Halo consolidates multiple safety mechanisms into **one configurable app** and shifts the user’s role from *actively requesting help* to *passively confirming safety*.

Core solution logic:
- Users start a **trip-based safety session** (instead of permanent tracking).
- Halo sends **automated check-ins**.
- If the user does not respond in time, Halo **automatically escalates** and informs selected **guardians**.
- Users can choose different safety modes (e.g., silent / interval / continuous) and decide how much monitoring fits their situation.

This approach directly addresses a validated real-world coping strategy: many people already call someone while walking home for reassurance — not because the person can intervene immediately, but because *someone is aware*. Halo systematizes this reassurance into a scalable digital system.

---

### Validation (Why we believe it works)
Halo’s concept was validated through:
- qualitative, exploratory research focused on **perception, emotions, and behavior**
- interviews showing recurring patterns (fear before danger, isolation, “calling someone” behavior)
- prototype-based discussions confirming that automation is perceived as **relieving** rather than intrusive
- market signals indicating acceptance of safety apps and location-sharing solutions

---

### Market Opportunity (What the numbers show)
Halo targets **women aged 15–50 living in urban areas in Germany**, with an initial focus on students and young professionals.

Market sizing was derived transparently via TAM–SAM–SOM:
- **TAM:** ~8.0M women with regular feelings of insecurity in urban areas  
- **SAM:** ~6.1–6.5M tech-affine women likely to use a safety app  
- **SOM (early phase):** ~155k–310k realistic early users from reachable student/young urban segments

Business model:
- subscription-based pricing: **€4.99/month**, **€49.99/year**, **Family plan €89.99/year**
- first-year revenue potential (based on conservative adoption + paid conversion assumptions): **~€0.8M–€1.8M**

---

### Result (What we achieved in this project)
The project delivers a clear problem–solution fit: Halo addresses perceived urban insecurity with a **proactive, automated, and configurable** safety workflow. The concept is supported by qualitative validation, competitor benchmarking, and a realistic subscription-driven market opportunity, providing a strong foundation for structured beta testing and growth.

## 2. Introduction 📌 (Florian)
### 2.1 Background and Context

**Urban life has two sides:**
- **Opportunity & mobility:** cities enable education, work, social life, and independence.  
- **Insecurity in daily routines:** many everyday situations still feel unsafe, especially when being alone.

**Typical situations where insecurity occurs:**
- commuting in the evening or early morning  
- using public transportation  
- walking alone through public spaces  
- moving through unfamiliar or poorly lit areas  

**Key tension (core problem context):**
- Cities can be **objectively safe** (crime statistics, infrastructure, police presence),  
  **but** people can still **feel unsafe** in real everyday situations.

**Why this matters:**
- Perceived insecurity changes behavior and restricts everyday freedom.  
- People adapt routines to reduce risk, for example:
  - avoiding certain streets or parks  
  - not going out alone at night  
  - choosing longer “safer” routes  
  - relying on friends/family for accompaniment  

**Who is especially affected:**
- women and young people are disproportionately impacted and often adjust their daily routines to minimize perceived risks.

---

### 2.2 Limitations of Existing Safety Solutions

A wide range of digital safety applications already exists, offering features such as:
- emergency buttons  
- location sharing  
- manual alerts to trusted contacts  

However, these solutions are often **fragmented** and require users to **actively initiate help** in stressful or uncertain situations.

**Core limitation: “Manual activation in the worst moment.”**
Most existing safety apps are **reactive**:
- they only work once the user already feels threatened or overwhelmed  
- the user must **recognize** the risk, **decide** to seek help, and **trigger** the system  

In practice, this is a critical barrier because in moments of:
- fear  
- distraction  
- uncertainty  
manual intervention can become difficult or unrealistic.

**Resulting gap:**
Even though safety tools exist, users can remain **unprotected in the moments before a situation escalates** — exactly when reassurance and support would matter most.

---

### 2.3 Project Objective and Solution Approach

**Project objective:**  
Explore how existing digital safety mechanisms can be combined into a **single, user-centered solution** that emphasizes:
- **proactive support**
- **personal control**

**Halo’s solution approach (one app, configurable by the user):**
Halo consolidates multiple safety functions into **one configurable mobile application**.
Users decide individually which safety options they want to activate, based on:
- their routines  
- their personal risk perception  
- the situation they are in  

This modular approach allows Halo to adapt to different contexts rather than applying a one-size-fits-all safety model.

---

#### Key feature focus: Proactive check-ins (automation)

**How it works:**
1. The user defines situations where check-ins should happen (e.g., walking home at night).  
2. Halo sends **automated push notifications** during these predefined situations.  
3. If the user does **not respond within a set timeframe**, Halo automatically informs a **designated guardian**.

**What this changes:**
- Traditional apps: user must actively request help.  
- Halo: user only confirms they are safe — and escalation happens automatically if they don’t respond.

**Benefit:**
This reduces cognitive and emotional burden in stressful situations, because the user does not need to take complex actions under pressure.

---

#### Manual control remains available

Halo still includes manual emergency features:
- users can actively request help whenever needed  

**In short:**  
By combining **proactive automation** with **optional manual control**, Halo aims to bridge the gap between existing safety tools and real-life user needs.

## 3. Problem Definition & Analysis (Lennard Kempa)
### 3.1. 📌 Description of the Central Problem

> **Key takeaway:** The core issue is the gap between **objective safety** and **subjective feelings of safety**.

---

Urban safety is increasingly characterized by a contradiction between statistical security and individual perception. Cities such as Munich are officially considered safe, with well-developed infrastructure, public services, and law enforcement systems. Despite this, many residents—particularly women and young people—experience persistent feelings of insecurity in everyday urban situations. The central problem addressed in this analysis is therefore not limited to crime itself, but rather the gap between objective safety and subjective feelings of safety.

---

This problem is intensified by the fact that most existing safety systems are fundamentally reactive. Traditional solutions such as emergency call numbers, police interventions, or basic safety applications typically become relevant only after a critical incident has already occurred. From the user’s perspective, this creates a sense of vulnerability during the moments before a potential threat arises. Situations like walking home alone at night, waiting at public transport stops, or moving through poorly lit areas often generate fear even when no direct danger is present.

---

Additionally, urban environments can amplify feelings of insecurity through structural and social factors. Empty streets, unfamiliar neighborhoods, limited visibility, and the presence of strangers contribute to a loss of perceived control. For many individuals, especially those who regularly navigate cities alone, these experiences result in constant alertness and stress. The slides highlight emotions such as fear, isolation, and loss of control, which summarize the psychological dimension of the problem.

---

Another core aspect of the problem is the lack of personalized safety solutions. Existing systems often apply the same response mechanism to all users, without considering individual routines, risk perceptions, or daily habits. As a result, users may feel that these solutions do not truly support them in real-life situations. The absence of proactive and individualized tools leaves a significant gap in urban safety, where people are technically protected but emotionally unprotected.

---

In summary, the central problem is the mismatch between urban safety infrastructure and individual needs. While cities may function efficiently on an institutional level, many people still feel unsafe in their daily lives. This disconnect reveals a critical weakness in current safety approaches and underlines the need for solutions that address not only physical protection but also emotional reassurance.

---

### 3.2. 📍 Relevance of the Problem

> **Key takeaway:** Feeling unsafe changes behavior, reduces freedom, and impacts quality of life—even without direct incidents.

---

The relevance of perceived urban insecurity extends far beyond personal discomfort. Feeling unsafe has a direct and measurable impact on how individuals use public spaces, organize their daily routines, and participate in social life. People who experience insecurity often adapt their behavior by avoiding certain areas, limiting nighttime activities, or relying on others for accompaniment. These behavioral changes reduce personal freedom and negatively affect overall quality of life.

---

From a psychological perspective, constant feelings of insecurity can lead to chronic stress, anxiety, and emotional exhaustion. Even in the absence of actual threats, the anticipation of danger creates mental pressure. Over time, this can weaken confidence, independence, and social engagement. The slides emphasize that safety is not only a physical condition but also an emotional state, making this issue particularly relevant in modern urban societies.

---

The problem is also highly relevant on a societal and economic level. Cities rely on active participation in public life, including education, employment, nightlife, and cultural activities. When large parts of the population feel unsafe, urban spaces lose their function as inclusive and vibrant environments. This can affect universities, businesses, and public institutions that depend on accessibility and trust in public infrastructure.

---

Technological development further increases the relevance of this issue. Smartphones are deeply integrated into everyday life, especially among young people. Despite this, their potential to provide proactive safety support remains underutilized. Many existing applications focus on emergency response rather than prevention or reassurance. This highlights a clear gap between technological possibilities and real user needs, reinforcing the importance of addressing the problem.

---

Finally, the relevance of urban safety perception is closely linked to social equality. Certain groups experience insecurity more intensely than others, leading to unequal access to public space. Addressing this issue contributes to fairer urban participation and strengthens social cohesion. Therefore, the problem is not only relevant on an individual level but also represents a broader challenge for inclusive and sustainable urban development.

---

### 3.3. 👥 Who Is Affected by the Problem

> **Key takeaway:** The impact is not equal—**women and young people** are disproportionately affected, and institutions feel the secondary effects.

---

While urban safety concerns can affect all city residents, the impact is unevenly distributed across different social groups. The slides clearly identify women, particularly young women, as one of the most affected groups. Many women report heightened awareness of potential danger in public spaces and frequently adapt their behavior to minimize perceived risks. This includes changing routes, avoiding certain times of day, or limiting independence in urban mobility.

---

Students represent another highly affected group. They often live in shared or temporary housing, rely heavily on public transportation, and maintain active social lives that extend into the evening or nighttime. Being away from familiar support systems increases feelings of vulnerability. For students new to a city, unfamiliar surroundings further intensify insecurity. The combination of independence and limited experience makes this group particularly sensitive to safety concerns.

---

Young professionals in urban areas are also significantly impacted. Long working hours, commuting during off-peak times, and frequent movement across the city expose them to situations where they may feel unsafe. Despite being technologically skilled and economically active, they often lack tools that provide emotional reassurance and continuous support. This highlights that insecurity is not linked to a lack of competence but to environmental and situational factors.

---

Beyond individuals, institutions such as universities, employers, and urban communities are indirectly affected. Persistent safety concerns can influence decisions about where people choose to study, work, or live. Cities that are perceived as unsafe may lose attractiveness, even if crime statistics suggest otherwise. This demonstrates that perception plays a crucial role in shaping urban reputation and development.

---

In conclusion, the problem affects individuals, social groups, and institutions alike. It restricts freedom, influences behavior, and shapes how urban life is experienced. Addressing perceived insecurity is therefore essential not only for personal well-being but also for maintaining inclusive, dynamic, and livable cities.


## 4. Methodology & Data Collection 📊 (Florian)

> **Purpose of this chapter:**  
> To explain how the problem of perceived urban insecurity was explored, validated, and translated into design decisions for the Halo solution.

---

### 4.1 Methodological Approach

The methodological approach of this project is **qualitative and exploratory** in nature. This approach was deliberately chosen because the central research focus lies on **subjective perceptions of safety**, **emotional responses**, and **everyday behavior**, rather than on objective crime statistics.

Perceived insecurity is a **psychological and situational phenomenon**. Emotions such as fear, isolation, and loss of control are highly individual and context-dependent, which makes them unsuitable for purely quantitative measurement. Qualitative methods allow for deeper insight into how and why these feelings emerge in everyday urban situations.

Given the **academic scope**, **limited timeframe**, and **early-stage nature** of the project, the objective of this methodology was **not statistical proof**, but rather the identification of **recurring patterns and unmet needs** that could inform solution design.

---

### 4.2 Research Objectives

The methodological process was guided by the following research objectives:

- Explore how individuals experience perceived insecurity in everyday urban situations  
- Identify emotional and situational triggers leading to feelings of unsafety  
- Understand existing coping behaviors and informal safety strategies  
- Assess whether proactive and automated safety mechanisms address an existing gap  

These objectives directly build on the **problem definition presented in Chapter 3** and serve as the foundation for the solution concept.

---

### 4.3 Data Collection Methods

To address the research objectives, a **combination of qualitative methods** was applied:

#### Desk Research
Relevant literature, public studies, and reports on:
- urban safety  
- gender-specific safety concerns  
- perceived insecurity  

were reviewed to provide **contextual grounding** and theoretical background.

#### Qualitative Interviews
Open, semi-structured interviews were conducted with individuals from the target group. The focus lay on:
- personal experiences  
- emotional reactions  
- everyday behaviors related to urban safety  

Participants were encouraged to describe situations **in their own words**, rather than responding to predefined answer options.

#### Prototype-Based Discussion
A functional prototype of the Halo concept was presented as a **discussion stimulus**. This enabled participants to react to concrete features such as:
- automated check-ins  
- guardian notifications  
- configurability  

and helped translate abstract ideas into tangible user perceptions.

---

### 4.4 Interview Design

The interviews followed an **open and semi-structured format**. A flexible interview guide ensured that key themes were addressed while allowing space for spontaneous responses and individual storytelling.

**Core interview themes included:**
- Situations perceived as unsafe in urban environments  
- Emotional reactions and perceived causes of insecurity  
- Existing safety-related habits and behaviors  
- Limitations of current safety solutions  
- Reactions to proactive and automated safety support  

This design minimized interviewer bias and supported honest and reflective responses.

---

### 4.5 Target Group and Sampling

The interviews focused on **women aged 18–30 living in urban environments**, with particular emphasis on:
- students  
- young professionals  

This group was selected due to:
- frequent exposure to situations associated with perceived insecurity  
- high mobility in urban spaces  
- strong digital affinity  

The sample size was intentionally **limited and non-representative**, reflecting the **exploratory character** of the project.

---

### 4.6 Key Qualitative Findings and Problem Validation

This section represents the **central validation of the problem** identified in Chapter 3.

Across interviews, several **consistent patterns** emerged that directly support the previously defined problem:

**Perceived insecurity as emotional and situational**  
Participants described insecurity as arising **before any concrete danger is present**, confirming the gap between objective safety and subjective perception.

**Feelings of isolation and loss of control**  
Urban situations such as walking home at night, waiting for public transport, or moving through unfamiliar areas were repeatedly described as moments where insecurity intensifies due to **being alone**, rather than visible threats.

**Calling someone while walking home**  
A particularly strong behavioral pattern emerged: many participants reported calling someone while walking home when feeling unsafe. Importantly, this behavior was **not motivated by the expectation of direct intervention**. Participants explicitly stated that they were aware the person on the phone could not actively help in case of danger. Instead, the call provided **emotional reassurance and a sense of presence**, reducing feelings of isolation.

This behavior strongly validates the assumption that **perceived safety is closely linked to emotional reassurance rather than emergency response**.

**Limitations of existing safety apps**  
Existing safety applications were often described as **reactive and cognitively demanding**. Participants highlighted that manual activation in stressful situations requires awareness and decisiveness that may not always be present. As a result, such solutions are often not used consistently.

**Perception of proactive and automated support**  
The idea of proactive and automated safety support was generally perceived as **relieving rather than intrusive**. Automated check-ins and escalation mechanisms were described as supportive because they shift responsibility from actively seeking help to passively confirming safety.

---

### 4.7 Methodological Limitations

The qualitative nature of the study and the limited sample size do not allow for generalization to the broader population. Additionally, feedback was collected at an early conceptual stage, limiting conclusions about long-term usage or monetization.

However, these limitations align with the **exploratory objectives** of an academic entrepreneurship project and do not undermine the validity of the identified patterns.

---

### 4.8 Implications for Further Validation

The methodological findings directly informed the design of the Halo solution. The strong emphasis on:
- emotional reassurance  
- automation  
- user control  

is reflected in the core features of the app.

Future validation is planned through a **structured beta phase**, allowing observation of real-world usage and a gradual transition from qualitative exploration to more structured validation methods. 

## 5. 📊 Market Analysis (Yannik)

This section explains **who Halo is built for**, **how big the opportunity is**, and **how we derived our market numbers** using a transparent TAM–SAM–SOM approach.

---

### 5.1 Target Market (Who we serve)

Halo is designed for **women aged 15–50 living in urban areas in Germany** who **regularly feel unsafe in public spaces** (especially when walking alone, commuting at night, or going home after events).

**Why this segment?**
- ✅ **High relevance:** personal safety concerns are strongly present in this demographic  
- ✅ **High reachability:** strong smartphone penetration and daily app usage  
- ✅ **Clear use-case:** “going home safely” is a repeated, frequent real-life situation  
- ✅ **Strong willingness to adopt:** safety-related apps already show traction internationally

**Core persona (short):**  
 *Student / young professional (15–50), urban, often traveling alone, wants a safety solution that works without constant manual actions.*

---

### 5.2 Market Size (TAM–SAM–SOM)

<img width="960" height="540" alt="Bildschirmfoto 2026-01-07 um 16 03 49" src="https://github.com/user-attachments/assets/54e65f53-582f-4471-9789-80195da18cec" />


We used the **TAM–SAM–SOM framework** to structure our market sizing.  
Important: TAM–SAM–SOM is not about “when we make money”, but about **how big the market is and what portion we can realistically target**—especially in the early phase.

---

#### 🟦 TAM — Total Addressable Market  
**Definition:** Everyone who could theoretically benefit from Halo.

**Scope (Germany):**  
Women aged **15–50**, living in **urban areas**, with **regular feelings of insecurity**.

**Calculation logic (transparent):**
- **17.4M** women aged **15–50 in Germany** *(Destatis)*  
- **~77%** live in **urban areas** *(Destatis urbanization share)*  
- **~60%** report feeling unsafe (e.g., at night / in public) *(Statista / YouGov)*  
➡️ Results in **~8.0M women** as a realistic *addressable* safety-relevant market

**TAM estimate:**  
 **~8.0 million potential users**  
 **~€23M / year** (high-level revenue opportunity estimate shown in the slide)

---

#### 🟦 SAM — Serviceable Available Market  
**Definition:** The part of TAM that is realistically reachable and likely to use a digital solution.

**Scope:**  
Tech-affine women with high smartphone usage and strong affinity for apps/tools.

**Logic:**  
From TAM, we narrow down to users who are **highly reachable digitally** and **likely to install/use a safety app**:
- **~96% smartphone usage** *(Bitkom)*  
- plus strong app usage readiness as part of our target’s daily behavior  
➡️ conservative reduction from **~8.0M → ~6.1–6.5M**

**SAM estimate:**  
 **~6.1–6.5 million users**  
 **~€18.5M / year** (as shown on the Market Opportunity slide)

---

#### 🟦 SOM — Serviceable Obtainable Market (Initial Target)  
**Definition:** What we can realistically capture in the first growth phase given time, marketing capacity, and rollout strategy.

**Scope:**  
Students & young urban women in major German cities (reachable early target group).

**Logic:**  
- We focus on the segment where we can build fast traction:  
   universities, campuses, urban hotspots, student communities  
- Reachable early target: **~3.1M** *(Destatis-based reachable cluster as used in our slide assumptions)*  
- Realistic **early adoption** in the first phase: **~5–10%** *(benchmark-based assumption)*  
➡️ **~155,000–310,000** early users

**SOM estimate:**  
 **~155k–310k users**  
 **~€0.8M–€1.8M / year** (using our pricing + typical conversion assumptions)

---

### 5.3 Pricing & Revenue Assumptions (How the € values are derived)

Halo is planned as a **subscription model**, aligned to competitor pricing and typical app monetization patterns.

**Planned pricing**
-  **€4.99 / month**
-  **€49.99 / year** *(annual discount, encourages retention and upfront cashflow)*  
-  Family plans **€89.99 / year**

**Benchmark anchor**
- Competitors like **Life360** price subscriptions around the same range, e.g. **~€5.99/month** (reference point used in our pricing decision).

**Conversion logic (simplified)**
- Not every user pays. Subscription apps often assume a **~5% paid conversion rate** (sometimes higher depending on value and urgency).  
- For conservative planning we use:
  - **5–10% adoption** from reachable early segment *(SOM step)*  
  - then **~5% paid conversion** into subscription customers *(revenue step)*

 This keeps the estimate realistic and defensible as an investor-style assumption.

---

### 5.4 Key Takeaways

📌 **Large addressable problem space** in Germany with a clearly defined demographic.  
📌 **Strong digital reachability** (smartphone usage + app behavior).  
📌 **Realistic early traction plan** via universities and urban communities.  
📌 **Subscription business model** with competitor-aligned pricing and conservative conversion assumptions.

---

## 6. Competitor Analysis

One of the major risks identified during the development of Halo was the possibility of becoming just another safety app in an already crowded market. The personal safety domain is characterized by a high number of solutions that often overlap in functionality, which increases the risk of limited differentiation and low long-term user adoption. This competitor analysis therefore aims not only to map existing solutions, but also to critically assess where Halo provides distinct value beyond existing offerings.

This section analyses the competitive landscape of personal safety and “walk-home” applications in order to position Halo within the existing market. The focus lies on direct and indirect competitors that address similar user needs such as feeling unsafe when moving alone, loss of control, isolation, and the predominance of reactive safety systems. The analysis compares core functionalities, strengths, weaknesses, and derives a clear differentiation for Halo.

### 6.1 Competitive Landscape Overview

The market for personal safety apps can be broadly divided into four categories:

1. **Emergency-focused safety apps** that prioritize rapid SOS activation and, in some cases, connection to professional emergency services.  
2. **Location-sharing and family safety apps** that emphasize continuous tracking and group monitoring.  
3. **Walk-home and peer-based safety apps** that focus on temporary trip monitoring and trusted contacts.  
4. **Platform-level safety features** integrated directly into mobile operating systems.

Halo operates primarily at the intersection of categories (2) and (3), with a strong emphasis on trip-based safety, configurable check-ins, and privacy-conscious design.

### 6.2 Main Competitors

The most relevant competitors for Halo are the following:

- **Noonlight**  
  Noonlight is a well-known safety app centered on emergency response. Its core interaction pattern relies on a panic button mechanism that triggers alerts to emergency services if the user fails to confirm safety. The app is widely recognized for its simplicity and reliability in acute emergency situations.

- **Life360**  
  Life360 is a large-scale family and group safety platform focused on continuous location sharing. It offers features such as real-time tracking, location history, and additional safety tools depending on subscription level. It is one of the most established players in the market.

- **bSafe**  
  bSafe provides a broad set of personal safety features, including SOS alerts, live location sharing, and various auxiliary functions. It positions itself as a comprehensive personal safety toolkit.

- **SafeNow**  
  SafeNow focuses on fast, low-threshold alarm activation, often in collaboration with institutions or defined “safe zones” such as campuses or events. It is particularly relevant in the European and German-speaking context.

- **KommGutHeim**  
  KommGutHeim is a German walk-home safety app that allows users to share their live location with trusted contacts during a trip and confirm safe arrival. The app places strong emphasis on simplicity and data protection.

- **Hollie Guard**  
  Hollie Guard is a personal safety app that combines alarm activation with the possibility of recording evidence (such as audio or video) during an incident. It is especially prominent in the UK.

- **Apple Check In**  
  Apple Check In is a built-in iOS feature that allows users to notify contacts when they arrive safely at a destination. While not a standalone product, it acts as a strong substitute for basic safety use cases among iPhone users.

### 6.3 Comparison of Strengths and Weaknesses

The following table summarizes the main strengths and weaknesses of key competitors in comparison to Halo:

| Competitor      | Core Strengths                                   | Main Limitations in Comparison to Halo |
|-----------------|--------------------------------------------------|----------------------------------------|
| Noonlight       | Reliable SOS logic, professional emergency focus | Primarily reactive, limited trip-based monitoring |
| Life360         | Comprehensive feature set, large user base       | Continuous tracking, privacy concerns, less calming user experience |
| bSafe           | Feature-rich personal safety toolkit             | Potentially complex UX, less structured safety process |
| SafeNow         | Fast alarm activation, institutional partnerships| Focus on alarm events rather than ongoing trip safety |
| KommGutHeim     | Clear walk-home use case, strong privacy framing  | Limited configurability and escalation logic |
| Hollie Guard    | Evidence recording, alternative alarm triggers   | Less focus on preventive, continuous safety |
| Apple Check In  | Seamless OS integration, no extra app required   | Very limited configurability and safety depth |

Overall, many existing solutions either focus on **reactive emergency handling** or on **permanent location tracking**. Few competitors provide a structured, configurable safety process that accompanies the user throughout an entire trip.

### 6.4 Differentiation of Halo

Halo differentiates itself from existing solutions through a combination of functional, experiential, and ethical design choices.

First, Halo treats personal safety as a **process rather than a single emergency action**. Users actively start a trip, optionally define a destination, and are accompanied through configurable check-ins. Missed check-ins trigger a clearly defined escalation logic, moving from reminders to notifications and, if necessary, emergency contact alerts. This approach directly addresses the problem of reactive systems by introducing preventive and continuous support.

Second, Halo offers **configurable safety modes** (Silent, Interval, Continuous), allowing users to adapt the level of monitoring to their personal comfort and context. This flexibility is largely absent in competitor solutions, which often enforce either constant tracking or minimal interaction.

Third, Halo emphasizes a **guardian network** built on trusted contacts rather than anonymous responders or permanent group tracking. Guardians gain visibility into active trips without accessing unnecessary historical data, reinforcing a sense of control and social support without surveillance.

Finally, Halo follows a **privacy-first approach**. Trip data is only collected when a trip is active and is automatically deleted after a defined period. In contrast to competitors that rely on long-term location histories or always-on tracking, Halo aims to minimize data retention and reduce the psychological burden associated with constant monitoring.

# 7. Solution Development (Karim)

## 7.1 Introduction and Methodological Approach

The development of the Halo Digital Guardian App followed an iterative, user-centered approach based on Design Thinking principles and agile software development methodologies. The solution finding process was grounded in systematic problem analysis, critical evaluation of existing market solutions, and evidence-based technological decision-making.

## 7.2 Problem Analysis and Requirements Definition

### 7.2.1 Core Problem Identification

The initial problem manifested in the societal challenge that individuals, particularly when walking home alone at night, experience feelings of insecurity. Existing market solutions showed significant deficiencies in privacy, usability, and psychological acceptance.

The needs analysis identified the following central requirements:

1. **Non-invasive safety monitoring**: Provide security without creating a sense of constant surveillance
2. **Privacy compliance**: Strict control over location data with automatic deletion
3. **Contextual adaptability**: Different safety modes based on individual risk assessment
4. **Social integration**: Integration of trusted contacts without dependence on commercial security services
5. **Low-barrier access**: Intuitive operation without extensive configuration

### 7.2.2 User Personas

The target group analysis differentiated between primary and secondary users:

**Primary Users**: Individuals actively starting a "trip" seeking protection (students, professionals with irregular hours, urban residents with elevated safety concerns)

**Secondary Users (Guardians)**: Trusted contacts who want to be informed about their protectees' status, with specific requirements regarding information density and alert logic

## 7.3 Solution Architecture (Karim)

### 7.3.1 Technology Stack Decision

The solution architecture follows a **mobile-first approach** with client-server architecture. The decision for cross-platform development using **React Native with Expo** was based on:

- Access to system-level features (background location, push notifications, action button)
- Platform coverage with single codebase (40-50% development time reduction)
- Mature ecosystem with pre-built, tested modules
- Strong community support and continuous development

**Backend Selection: Supabase**

Chosen for its PostgreSQL foundation, built-in Row Level Security, real-time capabilities, integrated authentication, and serverless functions.

### 7.3.2 Data Model

The data model encompasses the following core entities:

- **profiles**: User profiles with username, name, avatar
- **guardians**: Guardian relationships with status (pending, accepted, blocked)
- **trips**: Safety journeys with origin, destination, mode, and status
- **trip_guardians**: Many-to-many relationship linking trips to guardians
- **checkins**: Check-in events with scheduled time, response, and location
- **emergency_contacts**: Emergency contact list independent of guardians

Key design decisions included JSONB for flexible geodata storage, separate junction tables for M:N relationships, ENUM types for status fields ensuring database-level type safety, and comprehensive timestamps for complete audit trails.

## 7.4 Iterative Development Process

### 7.4.1 Phase 1: Proof of Concept

The initial phase focused on validating technical feasibility of critical components:

- Background location tracking on iOS and Android
- Push notifications with inactive app
- Supabase real-time integration for live updates
- Timer-based check-in logic with background tasks

**Key Insights:**
- iOS background location requires "Always Allow" permission and specific Info.plist configuration
- Android foreground service necessary for reliable background tracking
- Real-time subscriptions need reconnection logic for unstable networks

### 7.4.2 Phase 2: MVP Core System

Implementation of the Minimum Viable Product focused on establishing the fundamental trip management workflow, authentication system, and basic guardian network. The architecture was structured around service layer patterns with custom React Hooks for state management, enabling clean separation of business logic from UI components.

Key architectural decisions included implementing a trip-based model rather than continuous tracking, which fundamentally shaped the system's privacy-first approach.

### 7.4.3 Phase 3: Guardian System Enhancement

The guardian functionality was expanded to provide a comprehensive monitoring experience. The implementation addressed technical challenges related to real-time data synchronization, requiring optimization of subscription patterns to prevent performance degradation. Platform-specific considerations for background task reliability necessitated hybrid approaches, particularly for older Android versions.

Location privacy features were enhanced with optional anonymization mechanisms, balancing safety requirements with privacy concerns.

### 7.4.4 Phase 4: Emergency Response Integration

Integration of immediate emergency activation mechanisms, including in-app panic functionality and hardware integration with iOS Action Button. The implementation required native module development and careful consideration of false-positive prevention through multi-step activation patterns.

The decision to exclude commercial emergency service integration was made consciously, focusing instead on social trust networks to avoid regulatory complexity and maintain the application's core philosophy of community-based safety.

## 7.5 Evaluation of Alternative Approaches

### 7.5.1 Automatic Trip Detection

**Concept**: Machine learning-based detection of movement patterns for automatic trip initiation.

**Decision**: Rejected for MVP due to high false-positive rate, privacy implications, battery drain, and excessive complexity. Re-evaluated for post-MVP phase.

### 7.5.2 Peer-to-Peer Location Sharing

**Concept**: Direct P2P connection between guardian and user without server mediation.

**Decision**: Rejected in favor of server-mediated solution due to NAT traversal issues in mobile networks, unreliable connectivity, and offline scenario gaps.

### 7.5.3 Wearable Integration

**Concept**: Smartwatch integration for more discreet interaction.

**Decision**: Post-MVP feature. Primary focus remains on smartphone due to fragmented wearable platforms and limited distribution.

## 7.6 Quality Assurance Approach

Due to the safety-critical nature of the application, a comprehensive testing strategy was implemented encompassing unit tests, integration tests, and extensive real-device testing across multiple iOS and Android versions. Particular emphasis was placed on edge cases such as network interruptions, system-initiated app termination, and platform-specific background processing limitations.

The testing approach prioritized scenarios where system failures could compromise user safety, ensuring robust behavior under adverse conditions including unstable network connectivity and aggressive battery optimization policies.

## 7.7 Development Outcome

The solution development for Halo followed a structured, evidence-based approach that balanced technical feasibility, user experience, and privacy requirements. The chosen architecture based on React Native/Expo and Supabase proved robust and scalable for defined MVP requirements.

The iterative development process with continuous validation enabled systematic refinement of both technical implementation and user experience design. Critical technical challenges were addressed through platform-specific optimizations and architectural patterns that maintain consistency across iOS and Android while accommodating platform differences.

The resulting system successfully integrates complex background processing, real-time communication, and native device capabilities within a unified cross-platform application, demonstrating the viability of privacy-first safety solutions that empower rather than surveil users. 

# 8. Solution Concept (Karim)

## 8.1 Overview of the Final Solution

Halo is a mobile safety companion application that empowers individuals to feel secure during solo walks through a combination of intelligent monitoring, social trust networks, and privacy-first design. The solution operates on the principle of "empowerment without surveillance," providing users with full control over when, how, and with whom they share their safety status and location.

The application follows a trip-based model where users actively initiate safety monitoring for specific journeys rather than enabling permanent tracking. This approach respects user autonomy while providing robust protection during vulnerable moments.

## 8.2 Core Functionality and System Behavior

### 8.2.1 Trip Management

**Trip Initiation**

Users begin a safety session by creating a "trip" within the application. The trip creation process involves:

1. **Origin and Destination Selection**: Users can specify their starting point and destination using an integrated map interface with address search functionality. The system calculates optimal routes and estimated duration using the Google Maps Directions API.

2. **Safety Mode Configuration**: Three distinct modes are available:
   - **Silent Mode**: Minimal location tracking, check-ins only
   - **Interval Mode**: Periodic location updates at configurable intervals
   - **Continuous Mode**: Real-time location streaming for high-risk scenarios

3. **Guardian Selection**: Users select which trusted contacts (guardians) should monitor this specific trip. Multiple guardians can be assigned simultaneously.

4. **Check-in Interval**: Configurable safety check intervals ranging from 3 to 10 minutes, allowing users to balance between frequent contact and minimal disruption.

**Active Trip Monitoring**

Once initiated, the trip enters active monitoring state with the following continuous processes:

- **Background location tracking** maintains position awareness even when the app is inactive
- **Timer-based check-in system** schedules periodic safety prompts
- **Real-time data synchronization** with backend ensures guardians receive live updates
- **Route deviation detection** compares actual path with planned route (future enhancement)

**Trip Completion**

Users explicitly end trips by confirming safe arrival. The system then:
- Stops all background processes to preserve battery
- Sends confirmation notifications to all guardians
- Archives trip data with automatic deletion after 30 days for privacy compliance

### 8.2.2 Check-in System and Escalation Logic

The check-in system forms the core safety mechanism, implementing a proactive questioning approach rather than relying solely on panic activation.

**Check-in Flow**

At configured intervals, the system issues a local notification prompting: "Are you okay?"

Users can respond with three options:
- **I'm OK**: Confirms safety, resets escalation timer, updates guardians with timestamp
- **Need Help**: Immediately triggers emergency protocol, notifies all guardians and emergency contacts
- **No Response**: Initiates escalation sequence

**Escalation Sequence**

The escalation mechanism follows a three-tier approach designed to minimize false positives while ensuring rapid response to genuine emergencies:

**Level 1 - User Alert (0-2 minutes after missed check-in)**
- Strong haptic feedback (vibration pattern)
- Visual overlay on device screen
- Audio alert (if enabled)
- Secondary notification with extended response window

**Level 2 - Guardian Notification (2-5 minutes)**
- Push notifications sent to all assigned guardians
- Notification includes last known location and time since last check-in
- Guardians gain access to real-time trip view with user's location
- Option for guardians to contact user directly or escalate further

**Level 3 - Emergency Contact Activation (5+ minutes)**
- SMS messages sent to pre-configured emergency contacts
- Messages include location link, user information, and situation context
- Automatic sharing of trip details and user's current position
- Optional integration with local emergency services (future enhancement)

### 8.2.3 Guardian Network System

The guardian system enables users to build a trusted network of contacts who can monitor their safety journeys.

**Guardian Relationship Establishment**

1. **User Search**: Users search for other Halo users via unique username
2. **Request Sending**: User sends guardian request to potential guardian
3. **Request Acceptance**: Recipient reviews and accepts/declines request
4. **Bidirectional Relationship**: Once accepted, both users can act as guardian for each other

**Guardian Capabilities During Active Trips**

When a user starts a trip and assigns guardians, those guardians receive:
- **Trip Start Notification**: "User X has started a trip and added you as guardian"
- **Real-time Location Access**: Live map view showing user's current position
- **Check-in Status Updates**: Visibility into whether user is responding to check-ins
- **Route Information**: Origin, destination, and planned path
- **Direct Communication**: Ability to call or message the user
- **Trip Completion Notification**: "User X has arrived safely"

**Guardian Dashboard**

Guardians access a dedicated interface showing:
- All active trips they are monitoring
- Historical trip completion status
- Quick access to escalate situations if they detect concern
- Status indicators (on-time, delayed, missed check-in)

### 8.2.4 Panic Button and Emergency Activation

For situations requiring immediate intervention, the application provides instant emergency activation through multiple triggers:

**In-App Panic Button**

A visually prominent button accessible during active trips that:
- Requires two-step activation (press and hold) to prevent accidental triggers
- Immediately sends emergency notifications to all guardians
- Activates emergency contact notification with current location
- Streams continuous location updates until manually deactivated
- Triggers loud alarm sound (optional, configurable)

**iOS Action Button Integration**

For iPhone 15 Pro users, the physical Action Button is configured for emergency activation:
- Triple-press gesture triggers emergency protocol
- Operates even when device is locked
- Utilizes Apple's App Intents framework for background activation
- Provides haptic confirmation of activation

### 8.2.5 Emergency Contact Management

Distinct from the guardian system, emergency contacts represent individuals who should be notified in critical situations but do not need the Halo app:

- **Contact Information Storage**: Name, phone number, relationship, priority level
- **SMS-based Communication**: Receives text messages rather than app notifications
- **Prioritized Notification**: Contacts notified in order of assigned priority
- **Location Sharing**: Receives Google Maps link to user's last known position

## 8.3 User Interface and Experience Design

### 8.3.1 Design Philosophy

The interface adheres to principles of "calm technology" - technology that operates in the periphery of attention and promotes calmness rather than anxiety. Key design decisions include:

**Visual Language**
- **Primary Color**: Halo Blue (#5170FF) - conveys trust, security, and calmness
- **Typography**: Clean sans-serif fonts with high readability
- **Iconography**: Minimalist, friendly icons avoiding aggressive security imagery
- **Whitespace**: Generous spacing prevents cognitive overload

**Tone and Messaging**
- Reassuring language: "You're safe" rather than "Danger detected"
- Encouraging prompts: "Almost home!" instead of clinical notifications
- Non-alarmist alerts: Gradual escalation rather than immediate panic

### 8.3.2 Key User Flows

**First-Time User Onboarding**

1. Welcome screen explaining Halo's purpose and privacy approach
2. Email authentication
3. Profile creation (name, username)
4. Permission requests with clear explanations:
   - Location access: "Required for safety monitoring during trips"
   - Notifications: "Enables check-in reminders and guardian alerts"
   - Background processing: "Allows trip monitoring when app is closed"
5. Optional avatar upload
6. Guardian invitation (optional, can be skipped)
7. Interactive tutorial of trip creation

**Primary User Journey - Protected User**

1. **Pre-Trip**: Open app → Tap "Start Trip"
2. **Configuration**: Select destination on map → Choose safety mode → Select guardians → Set check-in interval
3. **Confirmation**: Review trip details → Tap "Start"
4. **Active Trip**: Receive periodic check-ins → Respond with "I'm OK"
5. **Arrival**: Tap "I'm Safe" → Trip ends → Guardians notified

**Secondary User Journey - Guardian**

1. **Notification**: Receive "X started a trip with you as guardian"
2. **Monitoring**: Open app → View guardian dashboard → See active trip on map
3. **Status Checking**: Monitor check-in responses in real-time
4. **Completion**: Receive "X arrived safely" notification

**Emergency Scenario**

1. **Missed Check-in**: User fails to respond to check-in prompt
2. **User Alert**: Device vibrates, displays alert overlay
3. **Still No Response**: Guardian receives notification after 2 minutes
4. **Guardian Action**: Views location, attempts to contact user
5. **Escalation**: If needed, guardian can trigger emergency contact notification
6. **Resolution**: User responds or situation is addressed, trip is ended

## 8.4 Value Proposition

### 8.4.1 User Benefits

**For Protected Users**

1. **Peace of Mind**: Tangible sense of security during vulnerable moments without need for constant vigilance

2. **Autonomy and Control**: Users decide when to activate protection, who monitors them, and what information is shared

3. **Privacy Preservation**: Trip-based model means no permanent tracking; location data automatically deleted after 30 days

4. **Non-intrusive Safety**: Check-in system operates in background; users only engaged when necessary

5. **Social Connection**: Strengthens relationships through mutual care rather than dependence on commercial services

6. **Accessibility**: Simple interface requires minimal technical knowledge; quick setup and intuitive operation

**For Guardians**

1. **Clarity and Information**: Clear visibility into protectee's status eliminates uncertainty and guesswork

2. **Actionable Alerts**: Notifications provide specific information enabling appropriate response

3. **Flexible Commitment**: Guardian role is trip-specific; no permanent obligation or constant monitoring burden

4. **Reciprocal Support**: Mutual guardian relationships enable both parties to provide and receive protection

### 8.4.2 Differentiation from Existing Solutions

**Compared to General Location Sharing Apps** (e.g., Find My Friends, Life360)
- Purpose-built for safety rather than general tracking
- Active escalation mechanism instead of passive location display
- Trip-based operation respects privacy between journeys
- Designed to be non-invasive and calming rather than surveillance-focused

**Compared to Personal Safety Apps** (e.g., bSafe, Noonlight)
- Social trust network rather than commercial monitoring services
- No subscription fees for core safety features
- Transparent, user-controlled privacy instead of corporate data collection
- Focus on prevention and de-escalation rather than purely reactive emergency response

**Compared to Emergency Alert Systems**
- Proactive check-in system catches issues before they become emergencies
- Graduated escalation prevents false alarms and emergency service overload
- Social connection element provides emotional support beyond technical functionality

### 8.4.3 Technical Advantages

1. **Cross-Platform Availability**: Single codebase deployed to iOS and Android ensures broad accessibility

2. **Real-time Communication**: WebSocket-based updates provide sub-second latency for guardian notifications

3. **Offline Resilience**: Local caching and queuing enables core functionality during network interruptions

4. **Battery Optimization**: Adaptive location sampling balances safety monitoring with power consumption

5. **Scalable Architecture**: Serverless backend scales automatically with user growth without infrastructure management

6. **Security-First Design**: Row-level database security and JWT authentication protect user data at multiple layers

## 8.5 Privacy and Ethical Considerations

The solution architecture embeds privacy as a foundational principle rather than an afterthought:

**Data Minimization**
- Only location data during active trips is collected
- No background tracking between trips
- Optional features require explicit opt-in

**User Control**
- Granular permissions for each guardian relationship
- Trip-by-trip guardian selection rather than blanket access
- One-tap data export and account deletion

**Transparency**
- Clear explanation of what data is collected and why
- Visible indicators when location tracking is active
- Open communication about data retention policies

**Ethical Design Choices**
- Avoid creating dependency or paranoia
- Empower rather than surveil
- Strengthen social bonds rather than replace human connection with technology

## 8.6 Technical Implementation Summary

The final solution is implemented as a React Native application using Expo framework, communicating with a Supabase backend (PostgreSQL database with real-time capabilities). The system leverages native device capabilities for background location tracking, local notifications, and action button integration while maintaining a web-based admin interface for data management.

The architecture supports concurrent active trips, multiple guardian relationships per user, and real-time updates to thousands of connected clients through efficient channel-based communication patterns. Data persistence follows ACID principles ensuring consistency of safety-critical information while automatic archival processes maintain privacy compliance.
  

## 9. Solution Validation 📍 (Florian)

> **Quick overview:**  
> This chapter validates (1) the *problem* (perceived insecurity) and (2) whether Halo’s *solution logic* matches real user behavior and existing market signals.

---

### 9.1 Validation Rationale

The validation of the Halo concept builds on two central pillars:  
first, the validation of the underlying problem through qualitative insights, and second, the assessment of whether the proposed solution meaningfully addresses this problem.

Given the academic scope of the project, validation does not aim to prove market success or long-term adoption. Instead, it focuses on evaluating whether the core idea of Halo aligns with real user behavior, existing safety practices, and established solutions in the market.

**Validation focus (what we validated):**

| Validation Pillar | What it checks | Why it matters |
|---|---|---|
| Problem validation | Are feelings of insecurity real, frequent, and behavior-changing? | Confirms relevance of the problem |
| Solution fit | Does Halo address the way people actually cope today? | Confirms conceptual fit before scaling |

---

### 9.2 Reference to Existing Safety Solutions

The relevance of digital safety solutions is already demonstrated by the widespread use of existing applications and features such as location tracking and emergency sharing. Applications like Life360 or built-in smartphone safety features indicate that users are willing to share their location and involve trusted contacts to increase their sense of safety.

These existing solutions validate the fundamental assumption that digital safety support and tracking-based mechanisms are accepted and trusted by users. Halo builds on this validated foundation and extends it by combining multiple safety functions into a single, configurable application.

**What existing solutions validate:**
- users accept **location-based safety support**
- users are willing to involve **trusted contacts**
- tracking/monitoring features are seen as legitimate in a safety context

---

### 9.3 Behavioral Validation through User Insights

As identified during the problem validation, a very common coping behavior among participants was calling someone while walking home in order to feel less alone and to ensure that someone would be aware if something happened. Importantly, participants explicitly stated that this behavior is not driven by the expectation of immediate intervention, but by reassurance and the knowledge that another person is informed.

This behavior directly supports Halo’s core concept. The app replicates and systematizes this reassurance mechanism by ensuring that selected guardians are informed automatically if a user does not respond to a safety check-in. In doing so, Halo transfers an existing and validated human behavior into a scalable digital solution.

**Observed coping behavior → Halo translation**

| What users do today | Why they do it | What Halo does |
|---|---|---|
| Call someone while walking home | Reassurance and “someone is aware” | Automated check-ins + guardian gets informed if no response |
| Keep contact “in the loop” | Reduced feeling of being alone | Systematized presence through monitoring logic |
| Seek emotional safety (not only emergency help) | Fear often arises *before* concrete danger | Proactive support instead of purely reactive tools |

---

### 9.4 Prototype Feedback

In addition to behavioral insights, the Halo prototype was presented to a small group of potential users from the target group. The prototype demonstrated key features such as automated check-ins, configurable safety options, and guardian notifications.

Feedback was generally positive and focused on the feeling of reassurance created by the system. Participants emphasized that while the experience does not fully replicate the emotional impact of having someone on the phone, the awareness that trusted contacts are informed and able to react in case of non-response provides a significant sense of security.

This feedback indicates that Halo successfully addresses the need for emotional reassurance and perceived control, even without requiring continuous manual interaction.

**Prototype feedback themes:**
- reassurance is the main benefit
- “someone is informed” creates a sense of control
- automated logic feels supportive rather than intrusive
- not identical to a live phone call, but still meaningful

---

### 9.5 Validation Outcome

Overall, the validation indicates that Halo addresses a relevant gap between existing reactive safety solutions and everyday user needs. The qualitative insights confirm that users seek reassurance, presence, and the knowledge that someone would be informed in case of an incident, rather than purely emergency-based intervention.

The existence and widespread adoption of established safety applications such as Life360 further supports the underlying assumption that users are willing to rely on digital safety services and to involve trusted contacts through location sharing and monitoring features. The success of these solutions suggests a general acceptance of safety-related applications as part of everyday life.

Halo builds on this validated foundation by offering a more flexible and proactive approach. By combining multiple safety mechanisms into one configurable system and shifting responsibility from manual activation to automated support, the solution aligns closely with existing user behavior while extending current offerings.

**Summary of what was validated:**
- the problem is real and behavior-changing (perception gap)
- users already use reassurance strategies (calling someone)
- Halo digitizes this behavior in a scalable way (check-ins + guardian escalation)
- market signals confirm acceptance of safety apps (e.g., Life360)

In summary, the validation supports the relevance and conceptual fit of the Halo solution. While further testing is required to evaluate long-term usage patterns, the current findings justify continued development and structured beta testing.  

## 10. Business Plan (Lennard Kempa)
________________________________________
### 10.1 Value Proposition   
Halo’s value proposition is centered on providing proactive, personalized safety for individuals in everyday urban situations. The app aims to close the gap between objective urban safety and subjective feelings of insecurity by offering continuous support rather than purely reactive emergency solutions. Instead of only responding after a critical incident occurs, Halo focuses on prevention, reassurance, and emotional security.  

The value for users lies in the feeling of being accompanied and protected, especially in situations that are commonly perceived as unsafe, such as walking alone at night or using public transportation. Halo addresses emotions such as fear, loss of control, and isolation, which are explicitly highlighted in the slides as key challenges of urban safety. By doing so, the app enhances not only physical safety but also psychological well-being.  

Another important element of the value proposition is personalization. Halo adapts to individual routines and daily habits, making safety support relevant and practical in real-life contexts. This distinguishes Halo from competing solutions that rely on manual activation or emergency-only features. Overall, Halo offers users peace of mind, autonomy, and confidence in navigating urban environments.  

---

### 10.2 Customer Segments   
Halo targets clearly defined customer segments that are particularly affected by feelings of urban insecurity. The primary customer group consists of women aged 18–30 living in urban areas, with a strong focus on students and young professionals. This segment is characterized by high smartphone usage, digital affinity, and openness to subscription-based services.  

Students are a key segment due to their lifestyle and mobility patterns. They frequently rely on public transportation, participate in social activities during evening hours, and often live away from family support systems. These factors increase their perceived vulnerability and make them more likely to seek digital safety solutions.  

Young urban professionals represent another important segment. Their daily routines often include commuting during early mornings or late evenings, moving through different parts of the city, and spending time alone in public spaces. Halo addresses their need for reliable and unobtrusive safety support integrated into everyday life.  

In the broader market, Halo also considers women aged 15–50 in urban areas as part of the total addressable market, while initially focusing on tech-affine early adopters to ensure strong adoption and engagement.  

---

### 10.3 Channels   
Halo is distributed exclusively through digital channels, with the mobile application available in both major app stores. This includes the Apple App Store and the Google Play Store, ensuring accessibility for the vast majority of smartphone users. App store distribution allows Halo to reach its target audience efficiently and supports rapid scaling without physical infrastructure.  

In addition to app stores, user acquisition is supported through campus marketing and social media channels. Universities serve as important environments for reaching students directly, while social media platforms enable targeted communication with young urban women and professionals.  

A referral system further supports organic growth by encouraging existing users to invite others. These channels align with the digital habits of the target group and ensure that Halo remains easily discoverable, accessible, and integrated into users’ everyday digital ecosystems.  

---

### 10.4 Customer Relationships   
Customer relationships at Halo are designed to be digital, continuous, and subscription-based. Users interact with the service primarily through the app, which provides ongoing safety support rather than one-time interactions. The subscription model encourages long-term engagement and establishes a continuous relationship between Halo and its users.  

A free trial lowers the entry barrier and allows users to experience the value of the app before committing financially. This builds trust and reduces hesitation, which is particularly important for safety-related services. Personalization features further strengthen the relationship by adapting the app to individual routines and needs.  

Community-oriented features, such as planned functions like “Walk Together,” support a sense of connection and shared responsibility. Overall, Halo’s customer relationships are based on trust, reliability, and emotional reassurance, while remaining largely automated and scalable.  

---

### 10.5 Revenue Streams   
Halo generates revenue through a subscription-based pricing model, which represents the sole revenue stream presented in the slides. Users can choose between multiple subscription options, including a monthly plan (€4.99), a yearly plan (€49.99), and a family plan (€89.99). This tiered structure allows Halo to address different usage patterns and household needs.  

The subscription model ensures recurring and predictable revenue, which is particularly suitable for a digital service with ongoing value. As the number of active users increases, revenue scales accordingly without the need for proportional increases in operational costs.  

A free trial is offered to attract new users and increase conversion rates. Financial projections in the slides indicate strong growth in both user numbers and revenue over time, highlighting the long-term sustainability of the revenue model.  

---

### 10.6 Key Activities   
Halo’s key activities focus on the development, maintenance, and continuous improvement of the mobile application. This includes software development, feature updates, and ensuring reliable technical performance. Planned AI-supported safety features indicate a strong emphasis on innovation and long-term technological advancement.  

Another central activity is user research and behavior analysis, which is explicitly mentioned in the roadmap. Understanding user needs and usage patterns is essential for improving personalization and ensuring that the app remains relevant in real-life situations.  

Marketing and user acquisition represent additional key activities. Campus marketing, social media campaigns, and referral systems are essential for reaching the target audience and expanding the user base. Together, these activities ensure product quality, user engagement, and sustainable growth.  

---

### 10.7 Key Resources   
The most important key resources of Halo are its technology, intellectual property, and team. The mobile application itself, including its underlying code and system architecture, represents the core intellectual property of the company. This proprietary technology enables Halo to deliver its unique value proposition and differentiate itself from competitors.  

Human resources also play a crucial role. The slides present a multidisciplinary founding team covering areas such as app development, UX and strategy, market research, and business operations. This combination of skills supports both technical development and strategic growth.  

Additionally, the digital infrastructure required to operate the app, such as servers and development tools, constitutes an essential resource. Together, these resources form the foundation for Halo’s functionality, scalability, and competitive advantage.  

---

### 10.8 Cost Structure   
Halo’s cost structure consists primarily of product and technology costs, marketing and user acquisition costs, and operational expenses. Product-related costs include app development, maintenance, and future feature expansion, particularly in relation to AI-supported functionalities.  

Marketing costs are high, especially during early growth phases. Campus marketing, social media campaigns, and referral incentives require continuous investment to attract and retain users. These costs are essential for building a strong user base and achieving market penetration.  

Operational and support costs include customer service, internal coordination, and general business operations. The financial overview in the slides indicates rising costs alongside increasing revenue, with a break-even point expected as the user base grows. This reflects a typical digital startup cost structure with high initial investment and improving margins over time.


## 11. Financial Plan (Profit & Loss)  (Florian)

> **Goal:** Provide a transparent and realistic overview of Halo’s financial logic — how the business model translates into **revenue**, **costs**, and **long-term viability**.

[PL_2025.xlsx](https://github.com/user-attachments/files/24494242/PL_2025.xlsx)


---

### 11.1 Purpose of the Financial Plan

The financial plan provides an overview of the **economic logic and scalability** of the Halo concept. As an academic project, the purpose of the financial model is **not** to predict exact financial outcomes, but to illustrate how the business model translates into **revenues, costs, and long-term viability**.

The Profit & Loss model is based on **conservative assumptions** and reflects a typical early-stage digital startup development.

---

### 11.2 Revenue Logic and Assumptions

Halo operates on a **subscription-based revenue model**. Revenue is generated through **monthly, yearly, and family subscription plans**, as presented in the business model.

Revenue growth in the financial plan is primarily driven by the **increase in active users over time**. The model assumes **gradual user adoption during the initial phase**, followed by **accelerated growth** as the product matures and awareness increases.

The financial projections are based on **consistent pricing** and do not assume additional revenue streams beyond subscriptions.

**Revenue Driver (simplified)**  
| Driver | What increases revenue? |
|---|---|
| Active users | More people using Halo |
| Subscription conversion | More users upgrading to paid plans |
| Retention | Users staying subscribed over time |

---

### 11.3 Cost Structure

The cost structure reflects the main cost drivers of a digital safety application. The largest cost components are related to **marketing and user acquisition**, **product development**, and **operational expenses**.

Marketing costs are highest during early growth phases, reflecting the need to build awareness and acquire users. Product and technology costs include development, maintenance, and future feature expansion. Operational costs cover general business activities and support functions.

This structure aligns with typical cost patterns of early-stage digital platforms.

**Main Cost Blocks (overview)**  
| Cost Block | What’s included? |
|---|---|
| Marketing & user acquisition | Campus marketing, social media campaigns, referral incentives |
| Product & technology | Development, maintenance, feature expansion |
| Operations | Support functions, coordination, general business activities |

---

### 11.4 Financial Development and Break-Even

The financial plan indicates an **initial loss phase**, which is characteristic for startups investing in product development and user acquisition. As user growth accelerates, **revenues increase at a faster rate than costs**.

Based on the assumptions in the P&L model, the financial development approaches **break-even** as the user base scales. This demonstrates the potential for economic sustainability once fixed costs are covered and marginal revenue increases.

**Interpretation (short):**
- Early stage: **invest first** (product + acquisition)
- Growth stage: **revenue scales faster** than costs
- Later stage: move toward **break-even** and sustainability

---

### 11.5 Summary and Interpretation

Overall, the financial plan illustrates that Halo follows a **scalable and subscription-driven business logic**. While early losses are expected, the model shows a **clear path toward financial sustainability** under realistic assumptions.

The P&L model supports the viability of the concept and provides a transparent framework for further financial refinement during future development stages.

## 12. Team 👥 (Yannik)
### Meet the Founding Team 

<img width="960" height="540" alt="Bildschirmfoto 2026-01-07 um 18 10 06" src="https://github.com/user-attachments/assets/aab09304-10ff-49e1-b9e8-af379898e9eb" />


Halo is built by a multidisciplinary team combining technical expertise, business thinking, and user-centered design. Each team member brings a clear focus area while working closely together on the overall product vision.

---

### Florian Pirkl — Finance & Business  
Florian is responsible for financial planning, business model development, and monetization strategy. His focus lies on pricing logic, revenue streams, cost structures, and long-term scalability of the business model.

---

### Lennard Kempa — Operations & Growth   
Lennard leads operations and growth-related topics. He focuses on go-to-market strategies, user acquisition concepts, partnerships, and the operational scaling of Halo during the early and growth phases.

---

### Karim El Bidani — App Developer   
Karim is the main developer of the Halo app. He is responsible for the technical architecture, core feature implementation, and ensuring that the app is reliable, secure, and scalable.

---

### Yannik Fuchs — UX & Strategy   
Yannick is responsible for user experience, product strategy, and the overall product vision. He focuses on translating user needs into intuitive features and shaping Halo’s long-term roadmap and positioning.

---

### Augustin Cerfreda — Market & Competitor Research   
Augustin is responsible for market analysis and competitor research. He evaluates existing solutions, identifies market gaps, and supports the strategic differentiation of Halo within the safety app landscape.

---

**Team Strength:**  
By combining technology, business, design, and market research, the team is able to develop a user-focused product with a clear business perspective and strong market positioning.

## 13. Conclusion & Reflection
This chapter summarizes what was achieved in the Halo project, what we learned along the way, which challenges shaped the outcome, and where the solution can be improved in future iterations.

---

### Summary of Results

Halo was developed to address a real and recurring everyday problem: the gap between **objective urban safety** and **subjective feelings of insecurity**, especially among women and young people in cities. The project showed that insecurity is often not tied to an immediate incident, but to situations where people feel **alone, exposed, and lacking control**.

The key outcome is a clear concept for a safety app that combines existing mechanisms into one system — but with a crucial shift in logic: Halo is designed to be **proactive and automated**, reducing the need for manual activation during stressful moments. Instead of forcing users to trigger help, Halo focuses on **automated check-ins** and a structured escalation process that informs trusted guardians if a user does not respond.

In addition, the project produced a transparent market sizing approach and a subscription-based business logic. Overall, Halo demonstrates a coherent problem–solution fit supported by qualitative insights and competitor benchmarking.

---

### Key Learning Outcomes

A central learning was that “safety” in cities is not only a technical or statistical topic, but strongly shaped by **emotions and perception**. This changed how the team approached solution design: rather than optimizing for emergency response only, the focus moved toward **reassurance and prevention**.

Another major learning was the value of a **qualitative and exploratory methodology** in early-stage product development. Interviews helped uncover patterns that would likely remain hidden in purely quantitative surveys, especially behavioral coping strategies such as calling someone while walking home.

From a product perspective, the team learned that differentiation in a crowded market requires more than adding features. The strongest differentiation for Halo is the **workflow and user experience**: trip-based protection, configurable safety modes, and automatic escalation instead of constant tracking or purely reactive panic functions.

---

### Challenges Encountered

One major challenge was balancing **automation and user control**. A safety solution must reduce friction, but too much automation can feel intrusive. Designing check-ins, escalation timing, and notification logic required careful trade-offs between reliability, user autonomy, and false alarms.

Another challenge was creating a convincing market sizing and monetization narrative while staying realistic. For an academic project, it was important to communicate the business potential without overstating certainty, especially regarding adoption and conversion assumptions.

Finally, the project faced typical constraints of early-stage development: limited time, limited validation sample size, and technical complexity around background tracking, notifications, and cross-platform reliability.

---

### Improvement Potential and Next Steps

The project also revealed clear areas for improvement. The most important next step is a structured **beta phase** with real-world usage testing to validate long-term behavior, retention, and the acceptance of automated escalation. This includes testing how users react to check-in frequency, how guardians respond to alerts, and how false positives can be reduced.

On the product side, further refinement is needed in personalization and situational flexibility — ensuring that Halo feels supportive, not stressful. Long-term improvements could include smarter context awareness, better guardian dashboards, and optional community-based features once a user base exists.

From a business perspective, future work should include deeper monetization validation (trial-to-paid conversion, pricing acceptance, and plan preference) and exploration of partnerships, especially with universities.

---

### Concluding Reflection

Overall, the Halo project demonstrated that perceived insecurity is a meaningful problem with behavioral impact, and that a proactive, automated approach can close an important gap left by many existing safety tools. The project created a strong conceptual foundation, but real-world testing and iteration will be essential to transform Halo from a validated concept into a scalable, trustworthy product. 
