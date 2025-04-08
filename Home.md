# Projeto assinador

Este arquivo descreve a estrutura de tabelas e classes relacionadas ao módulo `Signatures` do projeto Assinador.

## Premissas iniciais

Para atender as necessidades dos clientes do Tramitação Inteligente, o projeto deve seguir as premissas abaixo:

1. Permitir criar envelope de documentos;
2. Permitir usuário indicar quando o documento está pronto para ser assinado;
3. Permitir configurar a ordem de assinaturas;
4. Notificar signatários e acompanhar quem assinou e quem não assinou, mas SOMENTE quando todos os documentos do envelope estiver com status RUNNING;

## Descritivo

Ele define as tabelas do banco de dados e suas associações para gerenciar envelopes, documentos, assinantes e assinaturas. As tabelas incluem:

- **Envelopes**: Representam agrupamentos de documentos, associados a uma organização.
- **Documents**: Representam documentos que podem ter diferentes estados (rascunho, em andamento, finalizando, finalizado, cancelado) e possuem prazos e datas de finalização.
- **Signers**: Representam os assinantes de um documento, com informações como status, e-mail, tipo de assinatura, dados pessoais e métodos de confirmação de identida.
- **Signatures**: Relacionam documentos e assinantes, representando as assinaturas realizadas.
- **Signature Rules**: Definem regras de dependência entre assinantes, permitindo configurar assinaturas condicionais.

```rb
module Signatures
  class Envelope < ApplicationRecord; end
  class Document < ApplicationRecord; end
  class Signer < ApplicationRecord; end
  class Signature < ApplicationRecord; end
  class SignatureRule < ApplicationRecord; end
end

create_table :envelopes do |t|
  t.references :organization, foreign_key: true
  t.string :name

  t.timestamps
end

create_table :documents do |t|
  t.references :organization, foreign_key: true
  t.references :envelope, foreign_key: true
  t.string :status # draft, running, finishing, finished, canceled

  t.datetime :finished_at
  t.datetime :deadline_at
  t.datetime :deleted_at

  t.timestamps
end

create_table :signers do |t|
  t.references :document, foreign_key: true
  # t.references :contact, foreign_key: true

  t.string :status # pending, signed

  t.string :email
  t.string :sign_as # sign, applicant, defendant, lawyer
  t.string :phone_number
  t.string :documentation
  t.string :full_name
  t.string :birthday

  t.boolean :selfie_required, default: false

  t.datetime :last_remind_at
  t.integer :remind_count, default: 0

  t.integer :order, default: 1

  t.timestamps
end

create_table :signatures do |t|
  t.references :document, foreign_key: true
  t.references :signer, foreign_key: true

  t.timestamps
end

create_table :signature_rules do |t|
  t.references :signer, foreign_key: true
  t.references :depends_on, foreign_key: { to_table: :signers }

  t.timestamps
end
```

## Personalização por Envelope

No vídeo de apresentação do projeto inicial do assinador foi apresentado um protótipo inicial de baixa fidelidade, nesse protótipo a configuração de assinaturas e os documentos a serem assinados são parametrizados pelo envelope e não por documento.

A desvantagem dessa proposta de parametrização por envelope é que pode limitar a flexibilidade de configuração e aumentar a complexidade para o usuário. Por exemplo, num cenário onde o operador do sistema já configurou o envelope, informando o que cada signatário irá assinar, se houver a necessidade de adicionar um novo documento nesse envelope será necessário entrar em cada signatário e para marcar o novo documento do envelope.

Para manter a experiência do usuário, teria a possibilidade de criar o front-end por envelope, mas após submeter os dados, o back-end salvar as informações por documentos.
