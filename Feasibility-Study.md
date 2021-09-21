# GVSU Spherical Easel

![](https://www.gvsu.edu/cms4/asset/EE24AE20-9C2A-818B-AADA1C899F328A1B/markleft_2c_r[1554138164].jpg)

Kevin Holkeboer

Sam Isaacs 

Mark Bailey








# Table of Contents

[Overview](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#overview)

[Languages](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#languages)

[Framework/API](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#frameworkapi)

[Code Repository](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#code-repository)

[System Organization](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#system-organization)

[Development](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#development)

[Requirements](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#requirements)

[Division of Labor/Work Plan](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#division-of-laborwork-plan)

[Deliverables/Sprint Plan](https://github.com/KevinHolkeboer/CIS-467-Spherical-Math/wiki/Feasibility-Study/#deliverablessprint-plan)

# Overview
The Spherical Easel project is a digital tool designed to allow a diverse group of users to explore spherical geometry. The application displays a 2D representation of a sphere to be used as the basis of a graphing area. A number of graphical tools are available, such as points, lines, and circles, to be placed onto the sphere. The primary goal of the project is to modify and improve these tools and improve the user experience. 

# Languages 
The Spherical Easel application is largely written in Javascript. Since we are building onto existing features we will also be using Javascript.

# Framework/API
Vue.js
	The user interface uses Vue.js for its framework.

Two.js
	Two.js is used to render the spherical graphing space. 

Vector Express
	Can convert .svg files .eps files.

Gif.js
	Creates .gif files from a canvas element.

Socket.io 
        Creates sessions to allow sharing of a custom interface.

# Code Repository
Our code repository is going to start as a clone of the existing Spherical Easel repository. From there we are going to reserve the master branch for completed features that can be merged back to the original repository without conflicts. Additional branches will be created for each feature we implement. 

We will be using ZenHub to help follow the Scrum framework.

**New Issues** - New ideas for features or improvements will be placed here.

**Product Backlog** - This is for issues that will be worked on but aren’t being worked on currently.

**Sprint Backlog** - This contains all the issues that need to be worked on during the current sprint.

**In Progress** - When somebody is working on an issue, it will be placed here.

**Review/QA** - Before code is merged back to the Master branch the issue will be placed here to be reviewed by the other team members to ensure that there are no problems.

**Closed** - Issues that require no additional work and have been merged into master will be done.

# System Organization
The Spherical Easel application code is divided largely into two categories. There is the plottables directory which contains the information to render shapes on the sphere and the models directory which contains information about the structure and relationships of the shapes themselves. Every class in plottables has a corresponding class in models. This separation was done to allow for the replacement of Two.js with a different rendering framework if necessary in the future. 

# Development
This application will be locally developed on our own laptops. We have been granted access to a github repository that has already been extensively developed. In order to run the application we will all need to create a local server and use the same configuration files. This will ensure that the three of us are running in the same environment. If we run into any problems or have any questions, we can always ask our sponsors for any sort of support we may need along our development path.

# Requirements
File Conversion - Spherical Easel currently displays constructions using the SVG file type. A tool such as Vector Express can be used to convert them to EPS. The SVG image can be recorded to a canvas element then gif.js can create an animated .gif. For conversion to PGF/tikZ, the SVG data can be recorded and used to create a new file. 

LaTex label - MathJax allows the conversion of LaTex inputs to SVG or CSS fonts. 

# Division of Labor/Work Plan

The division of labor will be evenly split between the three primary devlopers.
Kevin, Sam, and Mark.

# Deliverables/Sprint Plan 
Sprint 1 - Sliders can be ‘played’ adjusting a construction variable automatically. Sliders’ ‘play’ end behavior can be set to stop, loop, or reverse. Play time step can be adjusted.

Sprint 2 - User profile can include which tools are available. Add shortcuts to the main graph display which can be set in the user profile.

Sprint 3 - Export constructions as EPS, TikZ, or GIF

Sprint 4 - Support for LaTex commands in Labels

Sprint 5 - Dynamic style changes base on view or construction parameters

Sprint 6 - Final presentation 
