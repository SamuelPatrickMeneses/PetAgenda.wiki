# Entrega 4.2 - CRUD de Pets

**Data de Entrega:** 31/05/2025  
**PR:** [https://github.com/SamuelPatrickMeneses/PetAgenda/pull/4](https://github.com/SamuelPatrickMeneses/PetAgenda/pull/4)
## 📝 Descrição Técnica
Implementação  do CRUD para a entidade `Pets`, incluindo:

- Operações básicas (Create, Read, Update, Delete)
- Soft delete com restauração possível
- Validações customizadas (espécie, peso, foto)
- Formulários dedicados para cada ação
- Relação 1:N com `users` (tutor)

## Video Esplicativo
[![Thumbnail do Vídeo](https://img.youtube.com/vi/S1w6fn2JsYA/0.jpg)](https://youtu.be/S1w6fn2JsYA)

## 🌟 Destaques da Implementação
- **Segurança**: Middleware de autenticação em todos endpoints
- **UX**: Endpoints específicos para formulários
- **Performance**: Paginação com 10 itens por página padrão

- Create: `POST /my/pets/create`
- Read: `GET /my/pets` (com paginação)
- Update: `PUT /my/pets/update/{id}`
- Delete: `DELETE /my/pets/delete/{id}` (soft delete)
- Validações customizadas

## 🛠️ Rotas Implementadas
| Método | Endpoint                   | Descrição                              |
|--------|----------------------------|----------------------------------------|
| GET    | `/my/pets`                 | Listagem paginada                      | 
| GET    | `/my/pets/new`             | Formulário de criação                  |
| POST   | `/my/pets/create`          | Criação de novo pet                    |
| GET    | `/my/pets/edit/{id}`       | Formulário de edição                   | 
| PUT    | `/my/pets/update/{id}`     | Atualização de pet                     | 
| DELET  | `/my/pets/delete/{id}`     | Soft delete (muda status para inactive)| 
