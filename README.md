# Informativos da TV — ADM Porto Franco

- `index.html` → tela das TVs (1 janela cobrindo todas as TVs; ou `?tela=N` para 1 janela por TV)
- `admin.html` → controle: configuração das TVs + cadastro (imagem, vídeo, texto, montar tela, Power BI/link)
- `render.js`  → desenho das telas montadas
- `config.js`  → Supabase (projeto BD_treinamentos: tabelas `tv_informativos`, `tv_config`, bucket `tv-informativos`)

Liberar outro usuário para o cadastro (SQL Editor do Supabase):

    insert into tv_admins (email) values ('email@exemplo.com');
