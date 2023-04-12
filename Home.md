# Automated Warehouse

This folder contains development scripts testing out an automated warehouse project.

> What all goes into logistics? I explore this by building a simulated automated warehouse and the systems needed to consolidate orders with multiple agents.
> 
> We first assume a spherical cow / 2D grid world layout for the warehouse, we will have N robots that can move items from load zones to stations, and then a system for tracking incoming Orders and fulfilling them with those Robots.
> 
> This breaks up into two parts, the algorithm side (MAPF) and the logistics/database side (inventory management system / automated warehouse).

The automated warehouse project utilizes a system of `Orders`, `Tasks`, and `Jobs` managed by a `Robot Allocator`, which assigns `Robots` to transport `Items` from `Item Zones` to `Stations` for assembly and order fulfillment.

*Note: WIP, not using MAPF yet for the full warehouse simulation (ie. robots collide currently), basic MAPF implemented at at the algorithm stage [#30](../issues/30)*

https://user-images.githubusercontent.com/434925/231566655-55ebb4af-31b1-48e4-8755-5d82d127ba2b.mp4

## How it works

```mermaid
graph LR
A[Receive Order] --> B[Create Tasks]
B --> C[Robot Allocator]
C --> D[Assign Jobs to Robots]
D --> E[Pick Items from Item Zones]
E --> F[Deliver Items to Stations]
F --> G[Complete Tasks]
G --> H[Assemble Order at Station]
H --> I[Order Completed]
I --> J[Free Station for New Order]
```

### Concepts

* Orders are comprised of various combinations of Items that need to be picked up and assembled.
* Items are located in designated Item Zones within the Warehouse.
* Stations are responsible for processing Orders. An Order is considered complete once all its associated Items have been delivered to the Station through a series of Tasks.
* The Warehouse contains multiple Stations for gathering and assembling Items to fulfill Orders.
* Robots are responsible for transporting Items from the Item Zones to the Stations within the Warehouse.
* Tasks represent the delivery of a specified quantity of an Item to a Station.
* Each Robot is assigned a single Job, which involves moving one Item to a Station.
* The Robot Allocator generates Jobs based on outstanding Tasks and assigns them to available Robots.
* As Robots complete their Jobs, the corresponding Tasks are fulfilled, eventually leading to the completion of Orders. Once an Order is completed, the Station becomes available for a new Order.
* This process continues indefinitely as new Orders are received and processed.

### Sequence diagram

```mermaid
sequenceDiagram
    participant OrderProcessor as Order Processor
    participant Database as Database
    participant RobotAllocator as Robot Allocator
    participant Robot as Robot
    participant ItemZone as Item Zone
    participant Station as Station

    OrderProcessor->>Database: Check for available Orders
    Database->>OrderProcessor: Return available Orders
    loop Process Orders
        OrderProcessor->>Database: Create Task entries for Order
        RobotAllocator->>Database: Query Task entries
        Database->>RobotAllocator: Return available Tasks
        RobotAllocator->>Robot: Assign Jobs based on Tasks
        loop Pick and Deliver Items
            Robot->>ItemZone: Pick Items
            Robot->>Station: Deliver Items
        end
        Station->>Database: Update Task completion
        Database->>OrderProcessor: Update Order Progress
    end
    OrderProcessor->>Station: Order Completed, Free Station
```

## Modules

### IMS [`Inventory Management System`](../tree/main/dev/inventory_management_system/)

A python module for tracking creating and tracking Orders, Items, Stations, and Tasks.

![ims_example](https://user-images.githubusercontent.com/434925/231309266-5c2232bd-d551-4d94-858d-d78de5655248.png)

### MAPF [`Multiagent Planner`](../tree/main/dev/multiagent_planner/)

![scenario4](https://user-images.githubusercontent.com/434925/231309286-3fe50c37-a834-4b14-9c5d-75d0e8807a10.gif)

A python module for finding paths in a 2D grid world for singular and multiple agents without collisions.

### [`env_visualizer`](../tree/main/dev/env_visualizer/)

A node module for seeing a live view of the tables of Orders/Stations and their status as they get completed.

![warehouse_view1](https://user-images.githubusercontent.com/434925/231309296-b2d56973-60f8-40ec-af2d-9d50cd62e041.jpg)

## Scripts

### [`world_sim.py`](../tree/main/dev/world_sim.py)

Simulates the environment and robots.

### [`robot_allocator.py`](../tree/main/dev/robot_allocator.py)

Manages Robot states and assigns Tasks to them, updating the warehouse as needed

### [`order_processor.py`]([../tree/main/dev/inventory_management_system/order_processor.py])

Manages open orders, assigns to stations, creates tasks, etc.

---

## Running

Run commands from this `dev` folder.

Either use the all-in-one `start_warehouse.bat` or individually start it with the following commands.

Start order processor and reset the inventory management database:

```sh
python -m inventory_management_system.order_processor reset
```

Start the world simulator

```sh
python -m world_sim
```

Run the order/station live visualizer (Need [flask](https://flask.palletsprojects.com/en/2.2.x/installation/) installed)

```sh
flask --app inventory_management_system.order_tracking_web_server --debug run
```

Run the world (the robots, zones,etc. on a 2D grid) live visualizer

```sh
node env_visualizer
```

Create fake orders with:

```sh
python -m inventory_management_system.fake_order_sender
```

---

## Tests

Using the python unit testing framework.

```sh
python -m unittest
```
