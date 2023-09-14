> This guide is an introduction to the web frontend. There is also [[a guide for the command line|CLI]].

To open the app in your browser, simply execute:
```shell
hatch run main
```

This will spin up a server on [http://127.0.0.1:5000](http://127.0.0.1:5000):

![Image of the homepage](https://github.com/Artemis21/pydis-jam23/assets/102916448/2f5c1ac3-7188-44f0-9efa-344446247d7b)

## Encode Message

### Open and upload an image:
![Upload an image](https://github.com/Artemis21/pydis-jam23/assets/102916448/122f86a4-d5b1-44ca-9b0f-ae433ef0a57b)

### Select a codec 
In the left menu, select a codec of your choice; we are going to use `SSDB` for this tutorial:

![Select a codec](https://github.com/Artemis21/pydis-jam23/assets/102916448/a37d09cb-39a2-4b61-87c7-dba4cdc52a5c)

### Click on `Hide a message`:
![Hide a message](https://github.com/Artemis21/pydis-jam23/assets/102916448/e7e6ffe3-4aa4-40e5-9886-d662349eb7e2)

### Enter the password and message, and then click `Encode`:
![Encode a message](https://github.com/Artemis21/pydis-jam23/assets/102916448/dd6dc36c-0472-4235-9b76-84bdbe6b1898)

### After encoding the message we want to save the encoded image:
![Save the image](https://github.com/Artemis21/pydis-jam23/assets/102916448/86d9e9fa-8b5c-465f-8ef6-9abb04351430)


## Decode Message

### Upload the image that contains the encoded message:
![upload-image](https://github.com/Artemis21/pydis-jam23/assets/102916448/122f86a4-d5b1-44ca-9b0f-ae433ef0a57b)

### Select the codec we used to encode the message:
![select-codec](https://github.com/Artemis21/pydis-jam23/assets/102916448/a37d09cb-39a2-4b61-87c7-dba4cdc52a5c)

### Click on `Extract a message`:
![image](https://github.com/Artemis21/pydis-jam23/assets/102916448/8a23b5c1-91ff-42d4-a7a6-04098c047f36)

### Enter the password that we used before and click `Decode`, and bam!
![image](https://github.com/Artemis21/pydis-jam23/assets/102916448/62ce0881-c00e-48ed-8e6e-7c369139de26)