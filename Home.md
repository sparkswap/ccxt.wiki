#### Installing on Sparkswap machine

1. clone the ccxt repo w/ the sparkswap branch `git clone -b adding-sparkswap git@github.com:sparkswap/ccxt.git
2. update brew with `brew update`
3. install deps for ccxt w/ `brew install python php tox pandoc`
4. build the ccxt project w/ `npm run build`
5. run the sparkswap example w/ `node examples/sparkswap-fetch-balances.js`
