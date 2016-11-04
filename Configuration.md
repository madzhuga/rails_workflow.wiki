Here I am going to explain how to use rails_workflow gem to build complex business logic in Rails application. I wanted to create one big tutorial but then decided to split it to several posts describing one demo application.

You can download demo application [here](http://github.com/madzhuga/rails_workflow_demo/). Please note that there is database dump (db/dump.sql). I will update this application according to tutorial updates.

I scaffolded Product, Order and OrderLine for that demo application. I am not trying to create real world application so those scaffolds is just to allow us to configure and create processes. I will not describe product and order in details – you can check commit ['Order and Product scaffolds'](https://github.com/madzhuga/rails_workflow_demo/commit/77283e3aa5439169971f603cd782f373fcac07db) if you need to check anything but this is just dummy models to demonstrate workflow.

Create few products so that customers will be able to creat orders. You just need to specify name, stock quantity and minimum quantity for any product. We will use minimum quantity later when we will add stock provisioning process. Or you can use dump I added to commit.

When everything is installed, navigate to http://localhost:3000/workflow/ and click ‘Processes’. You should see something like that:

