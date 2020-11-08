Dæmi 1

```
import time

import board
import digitalio

from Adafruit_Io import Client, feed, RequestError

ADAFRUIT_IO_KEY = 'aio_HEDX19DpcPC93jdnO54uzHJx0ZHK'
ADAFRUIT_IO_USERNAME = 'elvaragust'

aio = Client(ADAFRUIT_IO_USERNAME, ADAFRUIT_IO_KEY)

try:
    digital = aio.feeds('digital')
except RequestError: 
    feed = feed(name='digital')
    digital = aio.create_feed(feed)

 button = digitalio.DigitalInOut(board.D12)
 button.direction = digitalio.Direction.INPUT
 button.pull = digitalio.Pull.UP
 button_current = 0

 while True:
     if not button.value
         button_current = 1

     else:
         button_current
      print("Button", button_current)
      aio.send(digital.key, button_current)
      
      time.sleep(1)
```