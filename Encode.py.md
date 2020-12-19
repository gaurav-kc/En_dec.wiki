This component converts files into chunks. But there is added fun to this. 
At first, idea was to simply read the files, combine the binary data and break it into chunks. But what if, we add other stuff in this process? As of now, I have added 2 more stages, encode file and encrypt data. The files can be encoded as per the format into it's compressed representation. Further, those bytes can be encrypted before they are converted into chunks. Best part is, you can add your own encoding and encrypting mechanisms or change other details in your implementation. Also, each file here will also have a header which can store additional information you want to store.


![flowchart for encode](https://i.ibb.co/2kJ0tr8/Endec-encode.png)