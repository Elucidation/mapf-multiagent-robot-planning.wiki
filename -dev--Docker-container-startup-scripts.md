# Shared network for containers to talk on
docker network create aw-net

# Building images
docker build -t aw_base -f .\Dockerfile_alpine .
docker build -t aw_node -f .\Dockerfile_node .

# World Sim
docker run -w /home/app/mapf-multiagent-robot-planning/dev --net aw-net -d -it --name aw_world_sim --mount source=vol1,destination=/home/app aw_base:latest python -m world_sim reset

# Order Processor
docker run -w /home/app/mapf-multiagent-robot-planning/dev --net aw-net -d -it --name aw_order_processor --mount source=vol1,destination=/home/app aw_base:latest python -m inventory_management_system.order_processor reset

# Robot Allocator
docker run -w /home/app/mapf-multiagent-robot-planning/dev --net aw-net --env ZMQ_WORLD_SIM_HOST=aw_world_sim -d -it --name aw_robot_allocator --mount source=vol1,destination=/home/app aw_base:latest python -m robot_allocator

# Flask IMS webserver (access via port 5000)
docker run -w /home/app/mapf-multiagent-robot-planning/dev --net aw-net -p 5000:5000 -d -it --name aw_web_flask --mount source=vol1,destination=/home/app aw_base:latest flask --app inventory_management_system.order_tracking_web_server run --host=0.0.0.0

# Node webserver (access via port 3000)
docker run -w /home/app/mapf-multiagent-robot-planning/dev --net aw-net -p 3000:3000 -d -it --name aw_web_node --mount source=vol1,destination=/home/app node:latest node env_visualizer
# issues install zmq

# Working Node webserver with alpine
docker run -w /home/app/mapf-multiagent-robot-planning/dev -p 3000:3000 --net aw-net -e ZMQ_HOST='aw_world_sim' -d -it --name aw_web_node --mount source=vol1,destination=/home/app aw_node:latest


# Testing alpine
docker run -w /home/app/mapf-multiagent-robot-planning/dev --net aw-net -d -it --name aw_alpine_test1 --mount source=vol1,destination=/home/app alpine

apk add --no-cache py3-pyzmq py3-numpy py3-yaml py-pip py-flask && pip install --no-cache-dir python-socketio



docker run -w /home/app/mapf-multiagent-robot-planning/dev --net aw-net -d -it --name aw_dev --mount source=vol1,destination=/home/app aw_base

Running redis
docker run -d --net aw-net -p 6379:6379 --name aw_redis redis
