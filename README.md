# Microservices API Gateway with Service Discovery

A practical implementation of microservices architecture using Go, featuring an API Gateway with Consul service discovery. This project demonstrates how independent services can communicate through a centralized service registry without knowing about each other directly.

## Architecture Overview

API Gateway: Single entry point routing requests to appropriate services

Service Discovery (Consul): Central registry tracking all running services and their health

Microservices: Two independent services (users-service, products-service) that self-register with Consul

## Part 1: Project Structure

![alt text](assets/image.png)

## Part 2: Setting Up the Service Registry (Consul)

Run the Consul Docker Container: 

![alt text](<assets/Screenshot from 2025-08-21 13-18-08.png>)

![alt text](<assets/Screenshot from 2025-08-21 13-20-21.png>)

![alt text](<assets/Screenshot from 2025-08-21 13-24-14.png>)

## Part 3: Building the users-service

![alt text](assets/image-2.png)

## Part 4: Building the products-service

![alt text](assets/image-3.png)

## Part 5: Building the API Gateway

![alt text](assets/image-4.png)

## Part 6: Running and Testing the Full System

Terminal 1: users-service

Terminal 2: products-service

Terminal 4: api-gateway

![alt text](<assets/Screenshot from 2025-08-21 14-06-09.png>)

![alt text](<assets/Screenshot from 2025-08-21 14-11-16.png>)


### Test the End-to-End Flow: 

![alt text](<assets/Screenshot from 2025-08-21 14-44-22.png>)

![alt text](<assets/Screenshot from 2025-08-21 14-45-16.png>)

API-GATEWAY terminal displaying that the request has been received successfully and routed to the relevant services

![alt text](<assets/Screenshot from 2025-08-21 14-50-31.png>)

## Part 7: Demonstrating Resilience (Bonus)

Stop a Service: Go to the terminal running users-service and stop it

Check Consul UI - service status turns red

![alt text](<assets/Screenshot from 2025-08-21 14-52-16.png>)

Try accessing the stopped service through gateway - returns error

![alt text](<assets/Screenshot from 2025-08-21 14-53-11.png>)

Restart the service - automatically re-registers and becomes available

![alt text](<assets/Screenshot from 2025-08-21 14-55-01.png>)

This demonstrates the power of decoupled, resilient architecture where services can be updated, restarted, or scaled without reconfiguring other system components.


## Key Features

Service Discovery: Services automatically register with Consul on startup

Health Checking: Consul monitors service health with periodic checks

Dynamic Routing: API Gateway discovers and routes to healthy service instances

Resilience: System continues working even when individual services fail