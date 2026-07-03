# NOC_CDK

##

https://github.com/user-attachments/assets/b552abe5-5d05-4e0a-9a82-17aca9c28f0c

CDK draft demo


###TEST

https://7c08icp0zh.execute-api.eu-west-3.amazonaws.com 
arteris-chatbot-aws-test-frontend-*

#Start locally:

```

cd ~/projects/arteris-chatbot-aws/dist/test
python3 -m http.server 8002

 ```

Front End test is served at: http://localhost:8002

###PROD

prod/ https://g8oz03fzg7.execute-api.eu-west-3.amazonaws.com/
arteris-chatbot-aws-prod-frontend-eu-west-3-598967424083


*PROD WORKING URL on S3 bucket *
http://arteris-chatbot-aws-prod-frontend-eu-west-3-598967424083.s3-website.eu-west-3.amazonaws.com/
*Public access blocked in S3 bucket permission*

#Start locally:

```
cd ~/projects/arteris-chatbot-aws/dist/prod 
python3 -m http.server 8003

```

Front End test is served at: http://localhost:8003


| Environment | Build                              | Folder      | Local URL                             | Backend  |
| ----------- | ---------------------------------- | ----------- | ------------------------------------- | -------- |
| Test        | `./scripts/build-frontend.sh test` | `dist/test` | `http://localhost:8002`               | Test API |
| Prod        | `./scripts/build-frontend.sh prod` | `dist/prod` | `http://localhost:8003`               | Prod API |
