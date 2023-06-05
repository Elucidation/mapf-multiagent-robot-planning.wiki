The `kubernetes` folder contains the configurations yaml files for launching a kubernetes cluster on Google [GKE](https://cloud.google.com/kubernetes-engine)

There are two deployment scripts, the first creating the actual warehouse simulator, and the 2nd for the web server. Technically we could combine them.

1. **automated-warehouse-deploy-and-services.yaml**
   - Redis DB container (`redis-db`): This container runs a Redis server.
   - World Sim container (`world-sim`): This container runs the world simulation.
   - Order Processor container (`order-processor`): This container runs the order processor.
   - Robot Allocator container (`robot-allocator`): This container runs the robot allocator.

2. **automated-warehouse-web-deploy-and-services.yaml**
   - Node web UI container (`web-node`): This container runs a Node.js application for the web user interface.

| Kubernetes Configuration File | Container Name | Description |
| --- | --- | --- |
| automated-warehouse-deploy-and-services.yaml | redis-db | Runs a Redis server |
| automated-warehouse-deploy-and-services.yaml | world-sim | Runs the world simulation |
| automated-warehouse-deploy-and-services.yaml | order-processor | Runs the order processor |
| automated-warehouse-deploy-and-services.yaml | robot-allocator | Runs the robot allocator |
| automated-warehouse-web-deploy-and-services.yaml | web-node | Runs a Node.js application for the web UI |

At the moment, only 1 container is spun up for each. Technically, multiple node web servers could be spun up to handle larger user loads.