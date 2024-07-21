# DAY 2 :PAYLOAD INJECTION USING BURPSUITE IN  WINDOWS 
***
**BURPSUITE :** Burpsuite is a set of tool used for web application security testing ,and  vulnerability scanning. 
***

 
STEP 1: To launch Burp Suite on your windows , install Burp Suite community edition (free) on your windows machine. 
 
STEP 2: To configure your browser settings set the proxy to **127.0.0.1** and port no as of your choice **8080**, configure your browser to use burp suite as proxy ,open the browser  and browse a vulnerable website  **eg : Testfire – AltoroMutual**

STEP 3 : To download a payload  from GitHub open the browser and search 
***
`xss.payload.github ` .
***

 Download the zip file and extract it. 
 
STEP 4 : As a next step set the **intercept on** in the Burp Suite , thereby burp suite will start intercepting the process and start intercepting the http requests from the browser . 

STEP 5 : Right click on the current desktop page and click `send to intruder option .  `

STEP 6 :  Click the payload option on  the top, in the payloads settings , using the load option to load a payload from the downloads. 
  
STEP 7 : after loading the payloads click the **start attack** button  in order display parameters and analyze the payload injection . 

STEP 8 :  The payload has been successfully injected . 

Thus payload injection using burpsuite has been performed successfully.

[BURUPSUITE.docx](https://github.com/user-attachments/files/16325489/BURUPSUITE.docx)

 




