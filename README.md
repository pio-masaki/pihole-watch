
*NOTE* This project contains use of AI, and was aided in its creation by AI. I understand some are against the use of AI, and I fully understand, however I was limited in what I could accomplish alone. If you choose to skip the project because of the inclusion and use of AI in its creation, no hard feelings.

This is my experiment to have a local llm use its reasoning against Pihole dns logs.

The idea came about as pihole was rate limiting a device on my network however tracking it down was being difficult, so I figured I would try to get an llm to look at it and see. The script is a one time run, however it can be setup to run on a schedule if you prefer. The main machine is a spare laptop with a 4GB Vram gtx 1060 on it with 24GB system memory.

Model Choice: I opted for a model that's larger than VRAM for it's reasoning, I want it to make determinations of what it was looking at, and give its verdict + reason for it. The model still does it's task in about 2 minutes, plenty of time for the once an hour run it has. By default I went with Qwen 3.5 9B, however you can choose any model you prefer.  I won't get into setting up your llm, however I use a basic ollama cuda build on an ubuntu system.

This is the basic idea of what I wanted, however I plan to expand this a bit more. So far it runs fine.

Basic rundown of the steps to get this up and running:

Install ollama with: ollama pull qwen3.5:9b

I setup an ssh key: ssh-keygen -t ed25519 then ssh-copy-id pi@PI_IP (your pihole's username and ip address, pi is default) if you set a password here cron will fail with the ssh step since it can't use it.

On your pihole device allow access: sudo usermod -aG pihole pi (again, your pihole's username, pi is default)

On your llm machine test the connection: python3 pihole_watch.py

To have it run on a schedule like I do: crontab -e then add 5 * * * * /usr/bin/python3 /home/YOU/pihole_watch.py (adjust directories for your setup)

Generated reports will appear in ~/pihole-watch/

First run makes the baseline for domains, run2+ will begin checking against them for anything new.

If the top of the report has "VERDICT" then the llm ran and gave its output. If it says "LLM Step failed" then something broke between getting the logs and handing them over to your model in ollama and its just the stats from pihole.

More on the model and testing: Check your memory usage and if you have some to spare, or want to use a larger model you just have to change out the model: ollama pull qwen3.5:4b (whichever model you want to try, 4b instead of 9b here) then in the script change MODEL = "qwen3.5:9b" to 4b or whatever model you want to try. To test them in terms of time taken, you can use : time flock /tmp/pw.lock python3 ~/pihole_watch.py. If you open another terminal and run: ollama ps you can see the split of cpu/gpu, if your model choice is going off more than just the GPU, as it is in my case. If you wish to use the spike detection as well note that it will not pick it up if its running at the time, so going with a huge model that takes 30 minutes to run will possibly miss this. My setup runs in ~2 minutes.

Added the verdict to the file name for easier sorting.

Adding a way to tell the llm hostnames to go with the IPs next, this will make it easier to determine a device instead of just IPs.
