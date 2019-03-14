# Purpose
This microservice tutorial is intended to provide a toy project that implements a couple simple microservices within Docker containers, all orchestrated by Ansible. The purpose is to provide a simple framework within which one can play with building systems using a microservice approach. There will be accompanying videos that offer code walkthroughs.

# Status
* READY &mdash; The code is fully functional
* IN PROGRESS &mdash; The tutorial wiki is under development
* PLANNED &mdash; The walkthrough videos are planned

# Overview
The tutorial is based around a highly simplified view of the order processing flow at a coffee shop. Our little shop is part of a corporate chain. Menus are determined and controlled by headquarters, but the responsibility of tracking the individual orders is up to the store. Orders pass through a defined lifecycle of creation, preparation, serving, and closing.

# Video Walkthoughs
Collection of available videos [can be found here](https://github.com/charlesj68/microservice-tutorial/wiki/Video-Walkthroughs).

# Design Details

## Whole System
![Diagram showing system components and data flows](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/System%20Design.png)

In the world of this little shop, the menu is determined and controlled by a central source, corporate headquarters. Thus we need some service to provide us with the list of available menu items.

The lifecycle of an order is controlled by the shop. That lifecycle needs to be wrapped in its own service.

We will have a process called the simulation which will leverage the two services to simulate customers obtaining goods from the shop. It will take care of creating new orders, moving them through the preparation process, and checking the customers out of the shop.

So we can see that something is happening we need a viewer that can leverage reporting features of the orders service to give us a visual to track.

## Order Lifecycle
![State diagram showing the life cycle of an order as implemented within the tutorial](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/Order%20Lifecycle.png)

An order will go through a series of stages on its way to fulfillment:
* First, it gets created and entered into the system
* Then it goes through preparation by the staff and is eventually served to the customer
* After serving the order remains open until the customer pays and checks out
* Upon checkout, the order is closed

## Container inventory
![A diagram showing all the Docker containers that comprise the tutorial](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/Container%20inventory.png)

We will have six different interacting Docker containers to implement the system. Two of these will be images straight out of Docker Hub (mysqldb and mongodb). The other four are images that we maintain and build ourselves.
* We use a MySQL container image from Docker Hub to hold menu data and provide a service interface to it through a flask-based API in the corp container
* We use a MongoDB container image from Docker Hub to hold the order data, and provide a service interface to that also through a flask-based API in the locations container.
* The simulation is driven by a multi-threaded python app in the simulator container.
* Finally, we provide a way to check what is happening through a bit of front-end code in the viewer container.

## Microservice architecture
Utilizing [API Maps](https://hackernoon.com/visualising-complex-apis-using-api-map-f09f617acb32)
![A diagram showing the REST APIs defined by the project](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/Microservice%20architecture.png)

* Corp service
    * The corp service only has to provide the menus that the shop may offer. As such, there is only a single endpoint in our API.

* Locations service
    * The locations service is only slightly more complex because it has to support two use cases:
        * The creation, advancement, and resolution of orders; and
        * A set of queries that will enable the viewer application

## File structure
* ![folder icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/folder-icon.png) corp
    * Contains source code and a Dockerfile for the microservice interface into the Corporate menu database
* ![folder icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/folder-icon.png) docs
    * Contains resources used by our wiki documentation
* ![folder icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/folder-icon.png) locations
    * Contains source code and a Dockerfile for the microservice interface into the individual shop. This primarily
     supports the order lifecycle.
* ![folder icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/folder-icon.png) simulator
    * Contains the source code and Dockerfile for a container that will drive the simulation. It will utilize
    the Corporate and Location microservices to create orders and move them through the stages of their lifecycle.
* ![folder icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/folder-icon.png) viewer
    * Contains source code and a Dockerfile for a container that will provide a view into the contents of the Locations
    microservice.
* ![file icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/text-icon.png) .gitignore
* ![file icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/unknown-icon.png) hosts
    * The Ansible hosts file enumerates the inventory of machines that will participate in actions defined by playbooks. 
    In our case this contains only localhost, since we are running our various services in Docker containers instead of 
    orchestrating across different hosts.
* ![file icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/yaml-icon.png) playbook.yaml
    * The Ansible playbook that starts everything
* ![file icon](https://github.com/charlesj68/microservice-tutorial/blob/master/docs/static/md-icon.png) README.md