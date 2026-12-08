# URL Shortener

## 1. Build and run the container locally
The input to build the container is as follows:

```bash
docker build -t url-shortener .
docker run -d --name url-shortener -p 3000:3000 url-shortener
docker rm -f url-shortener
```

## 2. Configure Ansible
Before anything else, use the following input to set up ansible for use:

```bash
ansible-galaxy collection install community.docker
```

In inventory.ini, give your own VM's external IP, ssh user, and key path.
In deploy.yml, give the link to your repository.
Use Ubuntu.

## 3. Run the playbook
Use this to run the ansible playbook:

```bash
ansible-playbook -i inventory.ini deploy.yml
```
This will install Docker and Git, start and enable Docker, clones/update the repo, build
the image, and run the container. Rerunning SHOULD be 100% safe, unless something has been changed to make this not the case.

## 4. Verify with curl (run inside the VM)
Run a variety of separate curl commands in the VM, listed below:

```bash
curl -i http://localhost:3000/
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'
curl -i http://localhost:3000/<code>
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"not-a-url"}'
```
200 HTML, 201, 200 with the same shortUrl, and 400 (with a JSON error) are the expected outputs respectively.
'code' in the fourth command is a placeholder for the 6-character ID given when the URL is shortened (obtained from the above tests).

## 0. AI Usage
I used Claude AI to help build ansible and make absolutely certain that I wouldn't get lost between VM terminals. I also used it to help build the dockerfile and .dockerignore files to doubly ensure that no mistakes would be made and that I wouldn't get lost in the process. The output was proofed through my own extensive verifications, including making sure nothing would break on a second use, comparing the output of each curl command and making certain they gave the output that I was told they'd give, and ensuring containers didn't leave any duplicates.

## 0. Claude's Noted Discrepancy
According to Claude's own words, "the exam's example responses include an `existing` boolean. The provided `server.js` does not return it, and [Claude] did not modify the application. Duplicate prevention stillworks: the second request returns 200 with the same short URL." 

Maybe this is important, maybe not, but I did not change the initial files in the repo, so I was reluctant to follow these instructions.