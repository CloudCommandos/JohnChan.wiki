Make sure that you have bash-completion installed
```bash
apt-get install bash-completion
```

Check that bash-completion is installed
```bash
kubectl completion bash
```

Make bash-completion permanent
```bash
echo "source <(kubectl completion bash)" >> ~/.bashrc
```