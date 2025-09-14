# ⚡ Decentralized Energy Trading Platform (Bangalore)

> A peer-to-peer energy trading solution leveraging **IoT**, **Blockchain**, and **AI** to enable **secure**, **transparent**, and **efficient** solar energy sharing between households and small businesses in Bangalore.

---

## 🚀 Overview

With the rising demand for electricity in rapidly growing urban areas like **Bangalore**, existing power infrastructure faces strain, outages, and inefficiencies. Simultaneously, solar panel installations on rooftops often generate **surplus energy** that goes unused due to the lack of a suitable trading platform.

This project presents a **Decentralized Energy Trading System**, where households with **excess solar power** can **sell** it to nearby consumers through a secure online platform. Leveraging **IoT** for real-time energy monitoring and **Blockchain** for transparent transactions, the platform empowers communities to trade energy locally—enhancing grid efficiency and promoting green energy adoption.

---

## 🧩 Problem Statement

### Decentralized Energy Trading in Bangalore

> "Distributed energy resources require innovative platforms for peer-to-peer energy exchange, enhancing grid efficiency and sustainability."

### Key Challenges

- 🌆 **Urban Overload**: Bangalore’s rapid growth strains the central grid, leading to power cuts and high costs.
- ☀️ **Wasted Solar Energy**: Many rooftop panels generate surplus energy that cannot be shared or monetized.
- ⚡ **Grid Inefficiency**: Centralized systems cause transmission losses and peak-hour congestion.
- 🔒 **Lack of Trust**: No real-time visibility or reliable means of secure, peer-to-peer energy transactions.

---

## 🎯 Proposed Solution

### Smart IoT System for Solar Monitoring

1. **IoT-Based Measurement**  
   Microcontroller-based IoT devices (like **ESP32**) with **voltage and current sensors** are installed to measure real-time solar energy **generation** and **consumption**.

2. **Automatic Surplus Detection**  
   The device calculates **excess energy** by subtracting:
Excess Energy = Generated Energy - Consumed Energy
If the result is positive, the system flags the apartment as an energy **donor**.

3. **Web Platform for Trading**  
Producers and consumers sign up on a secure web platform. Producers can list available surplus energy, while consumers can browse and choose based on pricing, location, and availability.

4. **Direct Peer-to-Peer Matchmaking**  
Consumers select offers and initiate transactions directly with producers. The system handles payments and logs the transaction on the blockchain.

---

## 🔌 Core Features

- 🔌 **IoT Integration** – ESP32 tracks energy generation, consumption, and surplus in real time  
- 💱 **Buy & Sell Energy** – List surplus energy or buy from others in your locality  
- 💳 **Payment Integration** – UPI apps like PhonePe, Google Pay, Paytm supported  
- 📡 **Bluetooth + WiFi Support** – Flexible communication from devices  
- 🌐 **Scalable Web App** – Built with modern web technologies for smooth UX  
- 📊 **Transparent Blockchain Ledger** – Every transaction is immutable and traceable

---

## 👥 Target Users

| Role | Description |
|------|-------------|
| **Producers** | Households or apartments generating surplus solar energy |
| **Consumers** | Small businesses or homes seeking affordable, clean energy |
| **Grid Operators** | Benefit from improved load balancing and reduced congestion |
| **Government & Smart Cities** | Enable scalable green energy adoption and infrastructure optimization |

---

## 🔧 Tech Stack

| Layer | Technologies Used |
|-------|-------------------|
| **Hardware** | ESP32, Voltage & Current Sensors, Motors (for simulation) |
| **Firmware** | Arduino IDE (ESP32 sketches for data acquisition) |
| **Frontend** | HTML, CSS, JavaScript |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB / Firebase |
| **Blockchain** | Ethereum / Hyperledger (for transaction logging) |
| **Payment Gateway** | UPI API Integration (PhonePe, Google Pay, etc.) |

---

## 📲 How It Works – Step-by-Step

1. **Monitoring with IoT**  
ESP32 device reads real-time voltage and current to compute:
- Solar energy **generated**
- Electricity **consumed** by the apartment

2. **Surplus Energy Detection**  
When generated energy exceeds consumption:
Surplus = Generated (kWh) - Consumed (kWh)

3. **Listing on Web App**  
Producer logs into the platform and lists:
- Units available (kWh)
- Price per unit (₹)
- Preferred buyer type or open listing

4. **Consumer Browsing**  
Consumers log in and view:
- List of available energy sellers
- Price per unit
- Available units
- UPI payment options

5. **Transaction**  
- Consumer selects seller
- Pays via UPI
- Smart contract executes transaction and logs it to the blockchain

6. **Verification**  
- Transaction becomes visible on public ledger
- Energy balance updated in both accounts

---

## 🌱 Future Enhancements

- ☁️ **Cloud Integration** – Real-time sync, analytics, and remote monitoring across cities
- 🤖 **AI-based Recommendations** – Smart matchmaking between producers & consumers based on location, availability, and pricing
- 📱 **Mobile App Version** – Android/iOS apps for easier user access
- 📉 **Dynamic Pricing Engine** – Adjust prices based on supply-demand predictions
- 🛰 **Grid Operator Dashboard** – Live monitoring to aid in grid load balancing
- 🏙 **Smart City Compatibility** – API endpoints for urban infrastructure integration

---

## 🌟 Why This is Unique

| Feature | Benefit |
|--------|---------|
| **Immutable Data** | Blockchain ensures data can’t be altered—builds trust |
| **No Central Authority** | Fully decentralized, community-owned solution |
| **Real-time IoT Integration** | Energy data is live and reliable |
| **Smart Contracts** | Enables automatic, trustless transactions |
| **Transparency** | Every participant can verify and audit transactions |

---



