# Informativos da TV

- `index.html` → tela da TV (abre e fica rodando sozinha)
- `admin.html` → tela de cadastro (login)
- `config.js`  → endereço e chave pública do Supabase

Banco: Supabase **BD_treinamentos** · tabela `tv_informativos` · bucket `tv-informativos`.
Liberar outra pessoa para cadastrar (rodar no SQL Editor do Supabase):

    insert into tv_admins (email) values ('email.da.pessoa@adm.com');

A pessoa também precisa existir em Authentication > Users.

## Várias TVs juntas (links)
Base: https://isacclopes16.github.io/tv-informativos/

- Mesmo informativo em todas (sincronizadas): link normal em cada TV
- Parede 2x2 (uma tela gigante): `?tela=1&grade=2x2` … `?tela=4&grade=2x2` (1 e 2 em cima, 3 e 4 embaixo)
- Parede 4 lado a lado: `?tela=1&grade=4x1` … `?tela=4&grade=4x1`
- Cada TV um informativo diferente: `?tela=1&modo=fila` … `?tela=4&modo=fila`
