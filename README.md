Uses Node.js 20.
creates application working directory.
copy package files.
install dependencies.
copies app files.
port 3000.
starts app using server.js


installs Docker, Git, and the Python
Starts the Docker service.
clones GitHub repo.
builds Docker image.
runs container on port 3000.
configures container to restart automatically.

Run:
ansible-playbook -i inventory.ini deploy.yml

Each test is the test that I ran
Test 1:
curl http://localhost:3000

Test 2:
curl -X POST http://localhost:3000/api/shorten \
-H "Content-Type: application/json" \
-d '{"url":"https://www.google.com"}'

Test 3:
Same thing as the previous test.

Test 4:
curl -i http://localhost:3000/44d6d5

Test 5:
curl -X POST http://localhost:3000/api/shorten \
-H "Content-Type: application/json" \
-d '{}'
