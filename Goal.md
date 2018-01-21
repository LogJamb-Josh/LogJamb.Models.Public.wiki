The goal of this repository is to create a data model of a real world physical jamb that allows an engineer or AI to create or select a product that can be installed in or on the jamb.

I suppose this should also define a data model that allows a products dimensional requirements to be defined as well.  This would have to account for the space needed when the product is closed, open and through the change in position.

I we have both of these data models, we can also make a code first EF data migration in which the data models can be stored to a database.

If we have a definition for both data models, and the goal is to automate the process of determining if a product fits on a jamb, I suppose we can add the logic of determining if a product fits on a jamb as well.

If we automate the comparisons, that kind of changes the original intent of this repository, and may either require a name change, or a separation of the logic into another repository.