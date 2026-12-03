Jovem Forte | Peniel
Sistema pequeno e eficaz - funciona no celular e no computador.

Como usar no computador como servidor
cd jovem-forte-github
python3 -m http.server 8000
Depois abra no navegador: http://localhost:8000

No celular na mesma Wi-Fi: descubra o IP do computador (ex: 192.168.0.10) e abra http://192.168.0.10:8000

Publicar no GitHub Pages (grátis)
Crie um repositório no GitHub chamado jovem-forte
Suba estes arquivos (index.html + README.md)
Vá em Settings > Pages > Branch: main / pasta: / (root) > Save
Link ficará: https://SEU-USUARIO.github.io/jovem-forte/
Desenvolvimento
Edite index.html e dê git add ., git commit -m "...", git push
O GitHub Pages atualiza em 1-2 minutos.
Para testar local antes de publicar, use python3 -m http.server 8000
