Welcome to the node-red-contrib-whin FAQ page!

- Q: Are the messages secured?.
- A: Short answer is: No; your phone number and token will be sent in clear text over http to a proxy server, which is the relay we use to connect to whatsapp, and then send your message from Node-Red to your phone.

- Q: Is the node a whatsapp client?.
- A: No. The node will be sending post http requests to a whatsapp proxy we host on the cloud.


