```bash
# On vm-test-1
docker stack deploy -c stack.yml myapp
```

To update a service in the stack, you reference the service with `[STACK_NAME]_[SERVICE NAME]` as seen in `/react-cd.yml` & `/rails-cd.yml`:

```bash
docker service update --image archiebryann/react-router-app:latest YOUR_STACK_NAME_frontend
```
