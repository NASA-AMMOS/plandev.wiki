

Running an Aerie simulation requires a mission model that describes effects of activities over modeled resources, and a plan file that declares a schedule of activity instances with specified parameters.
A plan file must be created with respect to an mission model file, since activities in a plan and their parameters are validated against activity type definitions in the mission model.

Aerie takes the mission model and the plan file as inputs and executes a simulation. Simulation currently returns all resources declared in the mission model at a parameterized sampling rate. The simulation results format will be improved in upcoming releases. In later releases of Aerie will also return constraint violation results.

Here's a summary workflow to getting a simulation result from Aerie.
1. Install Aerie services following instructions on [Product Guide](https://github.com/NASA-AMMOS/aerie/wiki/Product-Guide)
2. Create an Merlin mission model following the instructions on [Developing a Mission Model](https://github.com/NASA-AMMOS/aerie/wiki/Developing-a-Mission-Model) page.
3. Upload the mission model to Aerie through [Planning Web GUI](https://github.com/NASA-AMMOS/aerie/wiki/Aerie-Planning-UI) or [Aerie API GraphQL graphical interface](https://github.com/NASA-AMMOS/aerie/wiki/Aerie-GraphQL-API-Software-Interface-Specification#graphql-playground).
4. Create a plan with the mission model using again the [Planning Web GUI](https://github.com/NASA-AMMOS/aerie/wiki/Aerie-Planning-UI) or [Aerie API](https://github.com/NASA-AMMOS/aerie/wiki/Aerie-GraphQL-API-Software-Interface-Specification#graphql-playground)
5. Trigger simulation via either interfaces listed above.