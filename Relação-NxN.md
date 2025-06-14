**Resolução da Issue**: #3 
**Branch**: `@SamuelPatrickMeneses/3/feature/PetCRUD` → `main`  
**Data de Entrega:** 14/06/2025  
**PR:** [https://github.com/SamuelPatrickMeneses/PetAgenda/pull/4](https://github.com/SamuelPatrickMeneses/PetAgenda/pull/4)

## Video Esplicativo
(pendente)<!-- [![Thumbnail do Vídeo](https://img.youtube.com/vi/<video id>/0.jpg)](https://youtu.be/<video id>) -->

## 📝 Descrição Técnica
relação entre users e pets.

### Definição das tabelas
```sql
CREATE TABLE `users` (
  `id` int PRIMARY KEY AUTO_INCREMENT,
  `phone` varchar(11) UNIQUE NOT NULL,
  `encrypted_password` varchar(255) NOT NULL COMMENT 'BCrypt',
  `is_active` boolean DEFAULT true,
  `last_login` timestamp,
  `created_at` timestamp DEFAULT (now()),
  `updated_at` timestamp DEFAULT (now())
);
CREATE TABLE `pets` (
  `id` int PRIMARY KEY AUTO_INCREMENT,
  `user_id` int NOT NULL COMMENT 'Tutor',
  `name` varchar(50) NOT NULL,
  `specie` enum('cachorro','gato','ave','roedor','reptil','outro') NOT NULL,
  `breed` varchar(50) COMMENT 'Raça (opcional)',
  `description` text COMMENT 'Detalhes físicos/comportamentais',
  `weight` decimal(5,2) COMMENT 'Em kg',
  `birth_date` date,
  `photo_url` varchar(255),
  `active` boolean DEFAULT 1,
  `created_at` timestamp DEFAULT (now()),
  `updated_at` timestamp DEFAULT (now()),
  FOREIGN KEY (user_id) REFERENCES users (id)
);
```
### Model classes
- app/Models/User.php
- app/Models/Pet.php