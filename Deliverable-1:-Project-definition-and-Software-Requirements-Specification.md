# 1. Introduction

## 1.1 **Purpose**

The purpose of this software is to create an online platform that connects farmers in the Valle de Aburra directly with consumers. The goal is to eliminate intermediaries, ensure fair pricing for agricultural products, and reduce waste, thereby improving the local agricultural economy and providing consumers with fresh, fairly priced produce.

## 1.2 **Scope**

This software product, named **AgroMerc**, will be a web service designed to facilitate the direct sale and purchase of agricultural products between farmers and consumers. The platform aims to achieve the following:

- **Create a direct link** between farmers and consumers in the Valle de Aburra region.
- **Provide a marketplace** that supports local farmers by offering fair prices for their products.
- **Reduce agricultural product waste** through efficient distribution.

# 1.3 Product Overview

## 1.3.1 Product Perspective

## 1.3.1 Product Perspective

The **AgroMerc** platform is a standalone web application designed specifically for the agricultural sector in the Valle de Aburrá. It interacts with external payment systems and logistics providers for delivery. The platform will provide:

- **User-friendly interfaces** for both farmers and consumers.
- **Secure payment processing** through integrated payment gateways.
## 1.3.2 Product Functions

The **AgroMerc** platform provides the following key functions:

- **User Registration and Management:** 
  - Farmers and consumers can create accounts, manage profiles, and track their history.

- **Product Listing and Search:** 
  - Farmers can list products, set prices, and update availability.
  - Consumers can search for products based on category.

- **Direct Communication:** 
  - An integrated messaging system to facilitate direct communication between farmers and consumers.

- **Order Management:** 
  - Consumers can place orders, and farmers can manage and fulfill these orders.

- **Payment Processing:** 
  - Secure payment options for transactions between farmers and consumers.

- **Analytics and Reporting:** 
  - Provide insights into sales, customer behavior, and product trends to farmers.

## 1.3.2 Product Functions

The **AgroMerc** platform provides the following key functions:

- **User Registration and Management:** 
  - Farmers and consumers can create accounts, manage profiles, and track their history.

- **Product Listing and Search:** 
  - Farmers can list products, set prices, and update availability.
  - Consumers can search for products based on category.

- **Direct Communication:** 
  - An integrated messaging system to facilitate direct communication between farmers and consumers.

- **Order Management:** 
  - Consumers can place orders, and farmers can manage and fulfill these orders.

- **Payment Processing:** 
  - Secure payment options for transactions between farmers and consumers.

- **Analytics and Reporting:** 
  - Provide insights into sales, customer behavior, and product trends to farmers.
## 1.3.3 User Characteristics

The target users include:

- **Farmers from the Valle de Aburrá's rural zone:** 
  - Typically with basic to moderate levels of digital literacy.
  - Primarily concerned with maximizing the value of their agricultural products.

- **Consumers:**
  - Ranging from individuals looking for fresh produce to local businesses needing consistent supplies.
  - They may have varying levels of technical expertise.

## 1.3.4 Limitations

- **Interfaces:** 
  - The platform must integrate seamlessly with existing payment and logistics systems.

- **Quality Requirements:** 
  - The platform must maintain high reliability, especially during peak usage times.

- **Safety and Security:** 
  - Data protection and secure transactions are critical to protect user information and build trust.

## 1.4 Definitions

- **Valle de Aburrá:** 
  - A region in Colombia comprising both rural and urban areas.

- **Intermediaries:** 
  - Entities or individuals that traditionally mediate transactions between farmers and consumers, often leading to higher costs and reduced farmer profits.

- **Direct-to-Consumer (D2C):** 
  - A business model where producers sell directly to consumers without intermediaries.

## 2. References
- **a.)** 
  -# Search Products 

  

 Input 

  

- Search Field: “potatoes” 

- Filter: 

  - Category: Potatoes 

  - Location: Colombia 

  - Price Range: $10 - $50 

  

 Output 

  

 Product List: 

  

1. Product: Red Potato 

   - Supplier: AgroProveed S.A. 

   - Price: $30/kg 

   - Location: Bogotá, Colombia 

   - Description: Fresh red potatoes, ideal for cooking. 

   - [View Details](#) 

  

2. Product: Criolla Potato 

   - Supplier: FreshFarms 

   - Price: $40/kg 

   - Location: Medellín, Colombia 

   - Description: High-quality criolla potatoes, unique flavor. 

   - [View Details](#) 

 

# Cost Analysis for an Intermediary Website in the Agronomic Sector 

  

 1. Requirement Definition 

  

 1.1 Functional Requirements 

- FR01: The platform must allow users to search for agronomic products (potatoes, yuca, onions, etc.) from different suppliers. 

- FR02: Suppliers must be able to register, update their information, and upload products. 

- FR03: The database must efficiently store information about products, suppliers, and transactions. 

- FR04: The platform must include a payment processing system that allows secure transactions between buyers and suppliers. 

  

 1.2 Non-Functional Requirements 

- NFR01: The platform must be scalable to handle up to 10,000 simultaneous users. 

- NFR02: Search response time should not exceed 2 seconds. 

- NFR03: Security must comply with SSL encryption standards and secure handling of personal data. 

- NFR04: The database must be capable of automatic backups and data recovery in case of failure. 

  

 2. Costs Associated with Requirements 

  

 2.1 Initial Costs 

- Platform Development (FR01, FR02): 

  - Design and Development: $15,000 

  - Domain and Hosting: $500 annually 

  - Database Integration (FR03): $3,000 

  

- Licenses and Software Costs (NFR03): 

  - SSL Certificates: $200 annually 

  - Development Tools: $1,000 

  

- Initial Marketing and Advertising (FR01, FR02): 

  - Advertising Campaigns: $5,000 

  - Brand Creation: $2,000 

  

 2.2 Operational Costs 

- Maintenance and Updates (NFR01, NFR02): 

  - Technical Support: $1,500 monthly 

  - Software Updates (FR01, FR02, NFR03): $2,000 annually 

  

- Personnel (FR01, FR02): 

  - Customer Support: $3,000 monthly 

  - Supplier Management: $2,500 monthly 

  

- Ongoing Advertising (FR01, FR02): 

  - Digital Marketing: $1,000 monthly 

  

 2.3 Variable Costs 

- Transactions and Commissions (FR04): 

  - Payment Processing: 2% of the transaction value 

  - Supplier Commissions: 5% of the sale value 

  

- Scalability (NFR01, NFR02): 

  - Server Capacity Increase: $1,000 additional for every 5,000 additional users 

  

 3. Risk Assessment 

  

 Supplier Dependence (FR02) 

- Risk: Key suppliers leaving the platform. 

- Mitigation: Diversify the supplier base and implement exclusivity contracts. 

  

 Market Competition (FR01) 

- Risk: Competition from other agronomic platforms. 

- Mitigation: Differentiate through exclusive features and high-quality customer service. 

  

 Database Failures (FR03, NFR04) 

- Risk: Data loss or downtime. 

- Mitigation: Implement daily backups and a disaster recovery plan. 

  

 Scalability and Performance (NFR01, NFR02) 

- Risk: The platform may not support growth. 

- Mitigation: Plan server capacity in advance and conduct regular load testing. 

  

 4. Verification and Validation 

- Verification: Conduct periodic code reviews, load testing, and scalability simulations. 

- Validation: Compare projected costs with actual costs and ensure the platform meets functional and non-functional requirements through acceptance testing. 

  

 5. Profitability Analysis 

- Break-Even Point: Determine the minimum number of transactions required to cover fixed costs and start generating profits. 

- Return on Investment (ROI): Estimate the time needed to recover the initial investment and achieve profitability.
