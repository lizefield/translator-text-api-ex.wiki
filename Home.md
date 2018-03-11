# User Microsoft Translator Text API sample
[Translator Text API Documentation](https://docs.microsoft.com/en-us/azure/cognitive-services/translator/)

# Setup

Add Translator Text API to your azure account.  
Then get your key.  

Write your key /modules/translator.js  

```
this.subscriptionKey = '__YOUR_KEY__';
```

```
npm install
npm start
```

# Translate
Access by browser

```
http://localhost:3000/[word]/[language]
```

[Supported languages in the Microsoft Translator Text API](https://docs.microsoft.com/en-us/azure/cognitive-services/translator/languages)

Return translated JSON