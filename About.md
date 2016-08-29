# Technical details

## What does it do?
MICE is a component responsible for visualizing the impact of change applied to an entity (model, resource, policy) and for requesting the user to accept or reject the change (it does not perform the change per se).

## What requirements does it fulfill?
Users need to be able to evaluate and understand in a user-friendly interface, how a potential change to an entity will impact the overall ecosystem.
Users need to be able to decide if they accept or reject the change.

## Is it a stand-alone tool? Does it use other existing services or tools?

No MICE is not a stand-alone tool, it requires to find and interact with the ERMR (Entity Registry Model Repository). MICE is called and supplied with a change (or set of changes) to an entity, and then queries the ERMR to retrieve the entity’s dependencies in order to produce a graph that visualizes the impact of the change to the rest of the ecosystem. 

## What expertise is needed for further developing the tool?

Web application development using the following technologies: PHP, JavaScript, HTML.

## How does it support preservation in general?

MICE allows the user to look at a proposed change to an entity and identify possible negative impacts or consequences of the change to the overall ecosystem before the change is submitted. Depending on the impact assessment, the user can later decide on whether to submit the change or discard it.

## How does it support the model-driven change management approach?

MICE provides reasoning capabilities to identify the impact of change based on the properties of the changed model and its relationships with other entities in the ecosystem.

## Future prospects for the tool?

The module will remain open source and can be extended by other developers in the community in the future.




