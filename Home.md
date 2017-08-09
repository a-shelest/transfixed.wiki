# Lambda Trader - Use Case

1. Create EC2 instance on Amazon AWS
2. Install _transfixed_ into your release directory:

          pip install -t ~/fixtrader transfixed

3. Find where _quickfix.so was installed and copy into your release directory as well:

          sudo pip install quickfix       
          sudo find / -name *quickfix* -exec cp {} ~/fixtrader/  \;
4. Copy fix directory, gain_config.ini and lambdatrader.py from _https://github.com/th3sys/transfixed/tree/master/use_case_ into your release directory:

          sudo mkdir ~/fixtrader/fix
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/lambdatrader.py -P ~/fixtrader/
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/gain_config.ini -P ~/fixtrader/
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/fix/FIX42.xml -P ~/fixtrader/fix/
          sudo wget https://raw.githubusercontent.com/th3sys/transfixed/master/use_case/fix/FIX44.xml -P ~/fixtrader/fix/

5. Copy gain_config.ini into congif.ini and update account, username, SenderCompID and password