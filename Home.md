Welcome to the BatchPack-JS-wiki wiki!

`npm install --save axios`

`import axios from 'axios';`

## Send an SMS

```
const BTOKEN = "BT*******";
const BATCH_API_KEY = "YOUR*BA-TCH*P-ACK*A-PI*KE-Y*IS*HERE***";
```

```
// SEND SMS
const sendSms = () => {
  const requestBody = {
    fromPhoneNumber: "BATCHPACK",
    toPhoneNumber: "+23481********",
    message: "This is the second JS test text"
  };
  axios
    .post(
      `https://api.batchpack.co/v1/company/send_message/${BTOKEN}`,
      requestBody,
      {
        headers: {
          apikey: BATCH_API_KEY,
          Accept: "application/json",
          "Content-Type": "application/json"
        }
      }
    )
    .then(response => {
      // DO WHAT YOU WANT WITH API RESPONSE DATA
      console.log(response);
    })
    .catch(error => {
      // Log response error
      console.log(error);
    });
};

sendSms();
  
```