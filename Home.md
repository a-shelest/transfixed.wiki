# Lambda Trader - Use Case

1. Create EC2 instance on Amazon AWS
2. Install _transfixed_ into your release directory:

          pip install -t ~/fixtrader transfixed

3. Find where _quickfix.so was installed and copy into your release directory as well:

          sudo pip install quickfix       
          sudo find / -name *quickfix* -exec cp {} ~/fixtrader/  \;