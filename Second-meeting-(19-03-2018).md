## Updates needed on last week's implementation
The implementation is functional but it would be great if some changes will be made:
- Eduardo will work on eliminating the huge bootstrap file that is currently linked to the repository. This file is not required, as it can be linked from the bootstrap page.
- Teji is going to add a KafkaServiceTest so the code coverage increases a bit and his pull requested can be merged.
- Carmen has to adapt the json parsers so only one library is used (Jackson) as currently we are also using 

## New features and architecture modifications
1. Before the meeting Labra reminded us that manager and dashboard should both access to the **same database**. This requires changes to our architecture, we could use MongoDB (bad idea 👎) or we could make Kafka listen for messages, so when the incident state is changed on the dashboard, the incident is also updated on the Manager.
2. Currently we don't have support for incidents' **expiration dates**. The requirements are not very clear about it, but what we do know is that they should only affect incidents sent through sensors and that once they expire they should be deleted. This doesn't make sense in our implementation, as only relevant incidents are stored (dangerous/abnormal values). 
3. For the third deliverable we should document somehow -most probably in a new wiki entry- the **user stories**.
4. UPDATE **DOCUMENTATION**, VERY IMPORTANT. WE MUST NOT FORGET.
5. The optional **chatbot** is currently being developed by Alejandro, who likes the field and has some previous experience on it.
6. Ideally, the **codecov** percentage would increase before the third deliverable. We will work on this once the previous points are addressed.
7. About the optional **alarm system** we don't know much about how it should work, so before diving into this we should ask the teachers for more information.

## For the fourth deliverable
Most probably we won't have time to develop the user stories for the third deliverable, so we will postpone it for the fourth deliverable.