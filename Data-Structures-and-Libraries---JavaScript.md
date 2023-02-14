## Describing a few important Data Structures in JavaScript
>This section will help with identifying the support JavaScript has. Is will handle questions like:
>* Is there a simple way to implement my problem?
>* How is the defined library supported/used?

---

#### Axios
>The axios library is a lightweight HTTP client. It will enable you to submit web requests to APIs and return responses. 

```JavaScript
const options = {
  method: 'POST',
  url: 'https://google-translate1.p.rapidapi.com/language/translate/v2/detect',
  headers: {
    'content-type': 'application/x-www-form-urlencoded',
    'Accept-Encoding': 'application/gzip',
    'X-RapidAPI-Key': 'f336aa198emsh98a111b08e33815p1df397jsne5918205175a',
    'X-RapidAPI-Host': 'google-translate1.p.rapidapi.com'
  },
  data: encodedParams
};
axios.request(options).then(function (response) {
  console.log(response.data.data.detections[0][0]);
}).catch(function (error) {
  console.error(error);
});
```
```
The above code will submit the API request to the desired host.
It requires a configured API token.
This will be of type POST to the designated API.
```