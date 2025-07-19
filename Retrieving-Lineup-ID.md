Unfortunately, I currently don't have a clever way to get a lineup ID.

So we'll have to leverage a third-party provider. On the bright side, once you save it, you won't have to get it again!

1. Go to https://tvtv.us/
2. Enter Zip Code and select city

![](https://github.com/user-attachments/assets/8d2fd9c9-d08f-4cb8-b002-a7f4b3368817)

3. Find provider you're interested in (I'll use RCN Cable - New York) and click on it

![](https://github.com/user-attachments/assets/7163e720-b4cd-477e-9353-45e29802a891)

4. After going to the TV Guide, you'll see `https://tvtv.us/ny/new-york/10001/luUSA-NY63086-X` in the address.
5. The lineup ID is `USA-NY63086-X`. It's the last part of the URL without the `lu` prefix.

And there you have it! You can include in the environment variable or as a flag. Read more on the [README.md](https://github.com/jef/zap2xml).