# 1) Salve os dois arquivos no mesmo diretório
mkdir -p data tools reports home-root

# 2) Construa a imagem
docker compose build

# 3) Suba o container
docker compose up -d

# 4) Entre no Kali
docker exec -it kali-linux bash