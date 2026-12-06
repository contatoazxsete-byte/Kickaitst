# Kick AI Viewer Android — MVP 0.1

Projeto Android Studio em Kotlin para um assistente flutuante. Esta entrega é código-fonte de um MVP, não um APK compilado.

## Recursos implementados
- Tela de configuração com intervalo de 10 ou 15 minutos.
- Personalidade configurável.
- Endpoint compatível com API Chat Completions e chave configurável (não embutida no código).
- Serviço de acessibilidade que coleta texto visível da janela ativa.
- Janela flutuante com iniciar, pausar e fechar.
- IA online para gerar sugestões contextuais.

## Limitações desta versão
- Ainda não foi validada com a árvore de acessibilidade real do app Kick. O app da Kick pode não expor mensagens do chat como texto acessível.
- Esta versão **não digita nem envia automaticamente** no chat. A janela exibe uma sugestão para revisão. A automação de envio depende de compatibilidade técnica e das regras da plataforma; não foi habilitada neste MVP.
- A chave da API é guardada nas preferências privadas do aplicativo nesta versão de desenvolvimento. Antes de distribuir, deve ser migrada para armazenamento seguro (Android Keystore/EncryptedSharedPreferences) e preferencialmente usar um backend próprio.
- O endpoint deve ser compatível com `/chat/completions`, por exemplo o endpoint de um provedor que você escolher.
- O projeto precisa ser compilado e testado em Android Studio num aparelho real.

## Como abrir
1. Instale Android Studio (versão recente).
2. Abra esta pasta como projeto.
3. Aguarde a sincronização Gradle.
4. Conecte o celular por USB com depuração USB ativada ou use um emulador.
5. Compile e execute `app`.

## Primeira configuração no celular
1. Abra Kick AI Viewer.
2. Informe endpoint, modelo e chave da API do provedor de IA.
3. Ative Acessibilidade para Kick AI Viewer em Configurações do Android.
4. Permita a janela flutuante.
5. Abra a live da Kick e inicie o assistente.

Use apenas de forma compatível com as regras da plataforma e respeite limites de chat e moderação.
