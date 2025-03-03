## Blog Post

From the artists within the data frame, I really enjoy a lot of their music. Usher is always a fun artist to listen to. I remember liking Usher a lot when I was younger, especially his club music because I could always dance to it. I remember two Super Bowls ago when he did the halftime show, which I thought was one of the better shows in the past decade. The most recent halftime show was definitely not my favorite. But I've never been a fan of rap music so that's not too surprising.
My favorite song from the list from Usher would be _DJ Got Us Fallin' in Love_ since that was always my favorite song to sing and dance to. I especially enjoy a lot of throwback music, mostly to the early 2000s, since that's when I was born and most of the music brings back a lot of memories.

## Code I Used

`import pandas as pd`

`spotify = pd.read_csv('https://bcdanl.github.io/data/spotify_all.csv')`

`spotify`

`Throwbacks = spotify["playlist_name"] == "Throwbacks"`

`data = spotify[Throwbacks]`

`data.drop_duplicates(subset = ["track_name"])`

`Usher = data["artist_name"] == "Usher"`

`data[Usher]`


