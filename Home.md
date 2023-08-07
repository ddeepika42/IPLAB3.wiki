# HTTP GET AND RESPONSR MESSAGE(FILE-1)

# 1.1 Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?
 Browser running HTTP version : 1.1
 Server running HTTP version :1.1
![1](https://github.com/ddeepika42/IPLAB3/assets/59677495/261bf3ad-ff51-445c-8a08-c81fff5156ee)

# 1.2. What languages (if any) doyour browser indicate that it can accept to the server? 
 Languages browser indicate : en -US
![2](https://github.com/ddeepika42/IPLAB3/assets/59677495/d984d836-0a1a-42e1-8b91-fa1f4bad54f8)

# 1.3. What is the IP address of your computer? Of the gaia.cs.umass.edu server? 
 Source address :10.11.131.169
 Destination address :128.119.245.12
![3](https://github.com/ddeepika42/IPLAB3/assets/59677495/7b1da820-fb83-4cbb-939f-d351cdf73d4a)

# 1.4.What is the status code returned from the server to your browser? 
 Status code :200
![4](https://github.com/ddeepika42/IPLAB3/assets/59677495/9dd421fe-ee68-4aa5-9011-a29d125db4b9)

# 1.5. When was the HTML file that you are retrieving last modified at the server? 
 Last modified : Mon 7 Aug 2023 05:99:01
![5](https://github.com/ddeepika42/IPLAB3/assets/59677495/614f8352-d2b1-4b33-b623-4c6da88ebddc)

# 1.6. How many bytes of content are being returned to your browser?
 Content length :128
![6](https://github.com/ddeepika42/IPLAB3/assets/59677495/8df56d57-36e0-4ecd-974f-734019cd8877)

# 1.7. By inspecting the raw data in the packetcontent window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.
 No, all the headers can be found in the raw data

# HTTP GET AND RESPONSE MESSAGES(FILE-2)
# 2.8. Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET? 
 If-Modified-Since in first GET req: NO

# 2.9. Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell?
 Yes, Type - text/html; charset=iso-7789-1\r\n
It indicates that the html/text response body delivered and displayed.

# 2.10.Second HTTP GET request from your browser to the server. 
  If-Modified-Since : Mon, 05 Aug 2023 05:59:01 GMT\r\n
![2 1](https://github.com/ddeepika42/IPLAB3/assets/59677495/525e48e2-14e0-44fb-aab4-fc6d530bb398)

# 2.11. HTTP status code and phrase returned
 Status Code: 304
 Status Code Description : Not Modified 
 HTTP/1.1 Response Phrase : Not Modified
 An HTTP 304 not modified status code means that the website you're requesting hasn't been updated since the last time you accessed it.
 It also indicates that the request last made from client can use its original cache copy without downloading it.
 ![2 11](https://github.com/ddeepika42/IPLAB3/assets/59677495/48a9be6e-22c8-4861-91bb-489aaa2f1632)

# HTTP GET AND RESPONSE MESSAGES(FILE-3)
 # 12. HTTP GET REQUESTS THE BROWSER SENT 

-Sent request :3
-Packet Number:103

# 13. STATUS CODE AND PHRASE FOR REQUEST

-Packet Number:175
-Status Code:200 
-Status Code Description:OK
-Response Phrase:OK

![3 13](https://github.com/ddeepika42/IPLAB3/assets/59677495/9423d45a-bd20-4fe2-8094-3c5762c03bca)

# 14. STATUS CODE AND PHRASE FOR RESPONSE
-Status Code:404
-Status Code Description :NOT FOUND
-Response Phrase: NOT FOUND

![3 14](https://github.com/ddeepika42/IPLAB3/assets/59677495/d564e1df-a6ad-4204-ade3-e46ce533600f)

# 15. Data containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?
-TCP Segments:5

# HTTP GET AND RESPONSE MESSAGES(FILE-4)
# 16. Status Code and Phrase for Servers Response at initial HTTP GET

-Status Code: 200
-Status Code Description:OK
Response Phrase:OK
![4 16](https://github.com/ddeepika42/IPLAB3/assets/59677495/e55ad65d-25a4-48df-9b0d-5161c627cfc6)

# 17. New Field include the HTTP GET message
-Authorization : Basic ZW1MjMWNTpYMkF3N3VZuG==\r\n

