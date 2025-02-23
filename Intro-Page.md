# ShrewTech - AI Powered Texting Channel
Welcome to the Shrew Crew's ShrewTech Wiki! In this wiki, we will post various resources such as diagrams, synopses of the inner workings of our product, and useful resources both for us and the users as well.

## Agents, Playbooks, and Google Cloud
New to our project is Google Cloud's Dialogflow CX service, which is what our client has chosen to move forward with to make our product. With Dialogflow CX, our project will now instead use Dialogflow's Agents and Playbooks in order to direct conversations form Twilio, into Google Gemini, and back to the user.

To put it simply, agents are short for Google Cloud's Conversational Agents feature, which is what our client has told us to use for our project. They are effectively AI bots that use an instruction set, the Playbook, in order to respond to the query it is given by Twilio. Once it has the user's message, it may respond accordingly, whether that be to answer the message directly using a database given to us by Sacramento City, or sending that query to another agent to answer. We can also use Dialogflow CX's Twilio integration in order to directly connect with our texting channel via GET/POST requests.
 
![IMG_0131](https://github.com/user-attachments/assets/9420a4ec-20d3-4995-a526-835fadf62143)

However, in order to post tickets with relevant information into Salesforce as well as validate the address of the caller with ArcGIS, we will need to develop tools and python scripts for Dialogflow CX to use. This is shown in the light-blue portion of the diagram. 
