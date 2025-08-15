Configuring your dashboard will be a tad cumbersome, however hopefully this guide will make this easier. If you need any assistance or clarification, please dont hesitate to message me.

Dernal's API used for the dashboard is ran on [discord-ext-prometheus](https://github.com/Apollo-Roboto/discord.py-ext-prometheus), a open-source extension to discord.py which inputs a good amount of data to Prometheus, an open source metrics tool. Prometheus can be used with a wide variety of visualization tools to view that data well, however I use Grafana, so I will be explaining how to do that.

To begin, you will need to install grafana and prometheus. You can do that with a package manager or on their websites. I also highly recommend that you have these auto-run as a service or similar on your production system, so you do not forget. From there, you should be able to start Dernal and with the env variable in place, prometheus API should be working. Along with that, grafana should be open on localhost:3000. From there, you will need to add a connection to grafana on the sidebar, and search for prometheus. Once you are on the 'settings' page for that source, just input the prometheus url (http://localhost:9090), save and test, and you should be good to go.

Now the hardest part: Finding what you want the dashboard to look like. There is a lot of data you can choose from, and everyone will have their prefrences. For example, here is how my dashboard configuration looks like. If you would like to copy mine, [here](https://files.catbox.moe/yxvrel.json) is the json you need to import this dashboard for, built off of discord-ext-prometheus's example dashboard.
![alt](https://files.catbox.moe/gxyepo.png)

