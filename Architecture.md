1. [Overview](#overview)(TODO)  
2. [WIKI Contents](#WIKI-Contents)  
3. [Component Dependency Diagram](#Component-Dependency-Diagram)
4. [Architecture Decision Records](#Architecture-Decision-Records)

***

## Overview

_TODO: Add a brief overview describing the application architecture here._

## System Architecture Diagram

The following diagram gives an overview of the Admin Assistant system architecture as it would be when deployed in production on the Microsoft Azure Cloud Platform.  

[[[/images/Architecture/System-Architecture-Diagram_V1o0o0.png|Admin Assistant System Architecture Diagram]]](https://raw.githubusercontent.com/wiki/SimonGeering/AdminAssistant/images/Architecture/System-Architecture-Diagram_V1o0o0.png)  
_Fig 1. System Architecture Diagram for the Admin Assistant Application - (Click for larger size)_


## Component Dependency Diagram

The following diagram shows the relationships between the various components of the Admin Assistant system.  

[[[/images/Architecture/Component-Diagram_V1o0o0.png|Admin Assistant UML Component Diagram]]](https://raw.githubusercontent.com/wiki/SimonGeering/AdminAssistant/images/Architecture/Component-Diagram_V1o0o0.png)  
_Fig 2. UML Component Diagram for the Admin Assistant Application - (Click for larger size)_

## Architecture Decision Records

TODO: Expand this per [the template](https://ardalis.com/getting-started-with-architecture-decision-records), for now, just notes on decision making. 

### Simplify Navigation to be hardcoded.
- Current navigation uses data binding to track navigation location - which module is loaded and the mode the app is in.
  This is causing overly complex and is preventing rapid UI prototyping. MVVM is appropriate for the entity edit screens and detail pages but the cost-benefit does not stack up for roop page and navigation mechanics. 
- Intent is to remove data-bound navigation and hard code the fixed set of routes for the given screens using URL navigation. 
  If state tracking is needed then navigation route change event handling can be used later.