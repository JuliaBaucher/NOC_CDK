# NOC_CDK

###TEST
API_BASE=https://7c08icp0zh.execute-api.eu-west-3.amazonaws.com

#Start locally:
cd dist/test
python3 -m http.server 8002
http://localhost:80

###PROD

prod/ https://g8oz03fzg7.execute-api.eu-west-3.amazonaws.com/

arteris-chatbot-aws-prod-frontend-eu-west-3-598967424083


*PROD WORKING URL on S3 bucket *
http://arteris-chatbot-aws-prod-frontend-eu-west-3-598967424083.s3-website.eu-west-3.amazonaws.com/
*Public access blocked in S3 bucket permission*

#Start locally:
cd dist/prod
python3 -m http.server 8003
http://localhost:8003
