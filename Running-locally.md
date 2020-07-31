### Mac users
* add to /etc/hosts
```127.0.0.1 musicianship.app```
-- this tricks nginx that we are coming from musicianship.app
* when accessing musicianship from the browser, chrome may flag the site as untrusted - to bypass type ```thisisunsafe```

### [Skaffold](https://skaffold.dev/) 
* Skaffold will automate tasks in a Kubernetes dev environment
* inside the pod, you must have a live reload like nodemon for the pod to refresh
* create react app by default will update when there is a change
* without code watcher, updates by scaffold will update the pod but not restart it