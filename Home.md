# Lambda Trader - Use Case

1. Create EC2 instance on Amazon AWS
2. Install _transfixed_ into your release directory and dependent libraries:

          sudo pip install -t ~/fixtrader transfixed
          sudo pip install -t ~/fixtrader trollius

3. Find where _quickfix.so was installed and copy into your release directory as well:

          sudo pip install quickfix       
          sudo find / -name *quickfix* -exec cp {} ~/fixtrader/  \;
4. Copy fix directory, gain_config.ini and lambdatrader.py from _https://github.com/th3sys/transfixed/tree/master/use_case_ into your release directory:

          sudo mkdir ~/fixtrader/fix
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/lambdatrader.py -P ~/fixtrader/
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/gain_config.ini -P ~/fixtrader/
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/fix/FIX42.xml -P ~/fixtrader/fix/
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/fix/FIX44.xml -P ~/fixtrader/fix/

5. Copy gain_config.ini into config.ini and update account, username, SenderCompID and password
6. Prepare package:

          cd fixtrader
          zip -r9 ~/fixtrader.zip *
7. Create lambda function:

          aws lambda create-function \
           --region us-east-1 \
           --function-name FixTrader \
           --zip-file fileb://fixtrader.zip \
           --role arn:aws:iam::... \
           --handler lambdatrader.lambda_handler \
           --runtime python2.7 \
           --timeout 30 \
           --memory-size 1024
8. Using Amazon AWS Console add environment variables for email_address, aws_access_key_id and aws_secret_access_key (to generate SMTP credentials)