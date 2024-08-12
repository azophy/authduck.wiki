This article would explain how to use Openidconnect.net (which is an OIDC Client Playground) to interact with Authduck (an OIDC Server Playground).

First lets open https://authduck.fly.dev . Save the url of well-known/openid-configuration link. we will need it later
![2024-08-13-040033_1366x768_scrot](https://github.com/user-attachments/assets/b763585a-ae65-41b4-a85c-d9c8b6c4b6f1)

Next open https://openidconnect.net
![2024-08-13-035647_1361x676_scrot](https://github.com/user-attachments/assets/0c90709f-978f-4325-938e-e6621b3c6604)

scroll down to configuration section. click the "configuration" button
![image](https://github.com/user-attachments/assets/0e01e47b-9c9e-4fd5-a3c8-493ef4e2a794)

You should see a configuration dialog. In "Server Template" field, pick "custom". After that paste the 'openid-configuration' link on the 'Discovery document URL' field, and then click the 'Use Discovery Document' button. After that you should see that most of the other fields would be filled automatically
![image](https://github.com/user-attachments/assets/9995f498-e6aa-42d2-8308-b4c31c4b3d44)

By default openidconnect.net would generate a random client id. You could use it as is, or pick a new client id. Just make sure the client id is unique to you as you would need it to distinguish the requests you make later.

As for the client secret you could fill it with whatever you want. Authduck would accept whatever client secret you send.

Click the "save" button. Now we are ready to start our simulation.

Lets start the first step. Click the "Start" button.

![image](https://github.com/user-attachments/assets/5d4ca584-129c-4304-928f-5889e626e473)

The browser should redirect to Authduck's callback page. Here you could adjust the responses that would be send by Authduck.

![2024-08-13-040947_1358x678_scrot](https://github.com/user-attachments/assets/e0746022-99b5-49f3-a463-d898269991c6)

If you click the "see client history" link, you could see that currently there are only 1 recorded request.

![2024-08-13-043107_1006x619_scrot](https://github.com/user-attachments/assets/bbc3745d-99f2-47fc-9ad9-cac872be4977)

Lets return to our callback page. If you scroll down a bit, you should see the "request" & "callback payload" section. The former gave you the details of the request receiver by Authduck, while the later let you define what response should you give. 

![image](https://github.com/user-attachments/assets/a3dbc22a-b908-49f1-a1eb-7fd5944b61c2)

You could change your callback payload to whatever you wish to response, but you should pay attention to the "code" field. This code would be used for the exchange step after this. Authduck already generated a random value for you, but you could change it as needed. Just make sure the value is unique enough to avoid conflict with other user's request.

Lets scroll down again, you should the "Code Exchange" section. This is where you define the response to give when the client exchanges the "code" you defined above. Authduck would response with an Access Token & an ID Token, both you could define in this section. Authduck would turn the payloads defined here into a proper JWT.

![image](https://github.com/user-attachments/assets/68cfa390-531c-4dee-9b10-eff8d32c230d)

After you are happy with you settings, click "Continue OIDC Process". You should be returned to Openidconnect.net into the "Exchange code from token" section.

![image](https://github.com/user-attachments/assets/ba697bc7-1863-49a4-b125-87644048754d)

Click the "Exchange" button. Openidconnect would now send the excahnge request in the background into Authduck, which in return would response with the payloads you defined earlier. I succeed, you should see the response from Authduck. Click "Next"

![image](https://github.com/user-attachments/assets/2f9e1a3d-d8a8-4535-b7b7-a171127c8246)

Now to finish things off, you could verify your ID token.

![image](https://github.com/user-attachments/assets/8366b3a4-e15f-47ae-80d8-21f0fc86e005)

You could inspect your token by clicking the "view on jwt.io" button. You could also click "Verify" button to verify the received token with public key provided by Authduck. Here is the example of successful verification

![image](https://github.com/user-attachments/assets/3e58de5c-d7d4-4d00-b284-8dd2ca97b2b9)

If you visit the client history page again, you could inspect all the received requests so far.
