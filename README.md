# Informativos da TV

- `index.html` → tela da TV (abre e fica rodando sozinha)
- `admin.html` → tela de cadastro (login)
- `config.js`  → endereço e chave pública do Supabase

Banco: Supabase **BD_treinamentos** · tabela `tv_informativos` · bucket `tv-informativos`.
Liberar outra pessoa para cadastrar (rodar no SQL Editor do Supabase):

    insert into tv_admins (email) values ('email.da.pessoa@adm.com');

A pessoa também precisa existir em Authentication > Users.
