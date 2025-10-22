# criar pasta e entrar nela
mkdir ong-platform && cd ong-platform

# iniciar git
git init
gh repo create nome-da-ong-platform --public --source=. --remote=origin
# (ou crie o repo no github.com e depois git remote add origin ...)
