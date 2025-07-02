**Issue**: #7
**Pull Quest**:[@SamuelPatrickMeneses/7/feature/imageUpload](https://github.com/SamuelPatrickMeneses/PetAgenda/pull/8)
## Video Esplicativo
[![Thumbnail do Vídeo](https://img.youtube.com/vi/i7ZL1b6D_a8/0.jpg)](https://youtu.be/i7ZL1b6D_a8)
https://youtu.be/
## 📝 Descrição Técnica
Implementação do sistema de upload de imagens para pets com:
- Validação de tipo e tamanho (max 2MB)
- Armazenamento seguro em `/assets/uploads/`
- Url salva na tabela `pets`
- formularios envião as imagens atraves do campo image
### Types of changes

<!--- What types of changes does your code introduce? Put an `x` in all the boxes that apply: -->

- [x] feat: permite o upload de imagens
- [x] refactor: modifica a /my/pets para exibir o conteudo emcards com imagens 
- [x] test: adiciona tests de aceitação para o upload de imagens
---

## 🛠️ Mudanças Realizadas

### ✨ rotas afetadas
| Método | Endpoint               | Descrição                          |
|--------|------------------------|------------------------------------|
| POST   | `//my/pets/create` | agora aceita upload de imagem             |
| PUT   | `/my/pets/update/{id}` | agora aceita upload de imagem          |
| GET   | `/my/pets` | a view foi modificada          |

### 🗂️ Arquivos Modificados
```plaintext
app/
├── Controllers/
│   └── PetController.php
├── Models/
│   └── Pet.php
├── views/pet/
│   └─── edit.phtml
│   └─── new.phtml
│   └─── index.phtml
public/
└── images/
|    └── pet_default.png
Dockerfile
```