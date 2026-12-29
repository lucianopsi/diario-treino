# Diário de Treino

App (PWA) para montar divisões de treino (ABC, ABCDE…), registrar séries e cargas, acompanhar a evolução e manter a sequência do mês com medalhas.

## Como instalar no celular (Android)
1. Abra o endereço do app no **Chrome**.
2. Toque em **Instalar app** (no aviso que aparece, no menu ⋮ › *Instalar app*, ou em Montar › Dados e backup).
3. O ícone **Treino** aparece na tela inicial e o app funciona sem internet.

## Como funciona o treino

- Treinar › editar › "Modelo: ABC ajustado" e "Modelo: superior/inferior (4×)" criam divisões prontas (sem apagar as existentes). O superior/inferior cria A (superior 1), B (inferior 1, posterior e glúteo), C (superior 2) e D (inferior 2, quadríceps), com cargas de referência tiradas do histórico. A divisão ABC continua salva.
1. Em **Treinar**, o app destaca o próximo treino pelo rodízio (A → B → C). Faltou ou a semana começou por outro treino? Toque na letra em **Próximo treino** para ajustar; depois do treino feito, o rodízio segue a partir dele.
2. **Iniciar** abre a lista de exercícios do dia com uma sugestão de por onde começar. Aparelho ocupado? Escolha qualquer outro da lista.
3. Na tela do exercício aparecem só as séries dele e a referência do histórico: última vez, recorde e se a carga subiu ou caiu. Campos vazios usam o valor em cinza ao marcar a série.
4. **Concluir exercício** volta para a lista com o próximo sugerido. **Finalizar** salva o treino.

## Prontidão do dia e faixa de repetições

Ao tocar em "Começar treino", o app pede a nota do sono e o índice de energia do relógio (os dois de 0 a 100, lidos no Samsung Health). Ele calcula a cor do dia pelo pior dos dois números e mostra as faixas embaixo de cada campo:

- Verde (sono 60 ou mais e energia 70 ou mais): treino completo.
- Amarelo (sono 45–59 ou energia 55–69): a sessão abre com uma série a menos por exercício e sem falha. O treino cadastrado não é reduzido por causa disso.
- Vermelho (sono abaixo de 45 ou energia abaixo de 55): a sugestão é descansar. Dá para treinar mesmo assim, e o app registra que a recomendação foi ignorada.

Os campos são opcionais. Os limites ficam em Ajustes › Prontidão do dia, onde também dá para desligar a pergunta. Sono, energia e cor ficam salvos junto com o treino.

No editor, o campo de repetições aceita faixa (por exemplo `8-12`). Quando você bate o topo da faixa em todas as séries, o treino seguinte avisa que é hora de subir a carga. O app não sugere quanto subir.

## Meta, semana cheia e cárdio

- Em Medalhas, o quadro **Desde o início** mostra números que só crescem: treinos, horas de treino e semanas na meta (no total, não seguidas). As medalhas cheias são da sequência atual; as de contorno já foram conquistadas antes e voltam a encher quando a sequência chega lá. Depois de uma quebra, o próximo alvo passa a ser igualar o recorde.

- A meta semanal (Ajustes) conta dias de musculação de segunda a domingo e define a sequência e as medalhas. Uma semana com um treino a mais que a meta é uma **semana cheia**, contada à parte em Início › Treinos da semana e em Medalhas.
- **Cárdio** se registra em Início › Cárdio (hoje ou ontem: atividade, minutos, distância opcional e intensidade) ou, durante o treino, em "Adicionar cárdio pós-treino". Num dia vermelho, "Descansar e registrar uma caminhada" abre o mesmo registro.
- O cárdio fica no Histórico e no total de minutos da semana, mas não conta na meta de musculação nem entra em rodízio, cargas ou relatórios. Na nuvem ele fica junto dos treinos (`sessions`, com `tipo: "cardio"`).

## Onde ficam os dados
- Sempre há uma cópia no aparelho (`localStorage`, chave `diario-treino-v1`). A versão 2.0 só acrescenta campos; uma cópia intacta da 1.x fica em `diario-treino-v1-copia-antes-2.0`.
- Com **Ajustes › Entrar com Google**, tudo é sincronizado no Firestore em `apps/treino/users/{uid}/…`:
  - `config/main` divisões, treinos e regra da sequência · `config/prefs` tema, gavetas, perfil
  - `sessions/{id}` um documento por treino (exclusão marca `apagado: true`)
  - `weights/{id}` pesagens · `live/current` treino em andamento
- Primeiro login: com dados só no aparelho, o app oferece enviá-los; com dados nos dois lugares, pergunta (juntar sem duplicar / manter a nuvem / substituir pela local). Antes, baixa um backup JSON.
- **Ajustes › Dados e backup**: exportar e importar backup JSON.

## Relógio (Samsung Health) e relatório do mês

- No Samsung Health: menu › Configurações › Baixar dados pessoais. Em Ajustes ou Evolução, toque em **Importar dados do relógio** e escolha o `.zip` da exportação ou os `.csv` da pasta.
- O app lê só sono, FC/VFC noturnas (índice de vitalidade), passos, treinos de força e composição corporal, e guarda um resumo por dia em `apps/treino/users/{uid}/health/{AAAA-MM-DD}`. Os arquivos originais não saem do aparelho. Importar de novo só acrescenta ou atualiza dias.
- **Evolução › Relatório do mês**: semana a semana, treinos, duração, volume, progressão de carga, sono e VFC comparada com a média dos 60 dias anteriores, com uma leitura em texto. Abaixo, leituras do mês: treino × recuperação, sono × desempenho e pré-treino × sono. Cada leitura exige uma quantidade mínima de dados.
- **Pré-treino**: marque o chip na tela do treino em andamento (ou depois, no Histórico).

## Corpo (composição corporal do Galaxy Watch)

- A fonte é a medição de composição corporal do relógio. No relógio, informe o peso da balança e meça; depois importe a exportação do Samsung Health. Todas as medições já feitas entram de uma vez, e importar de novo não duplica (cada medição tem o identificador do Samsung Health).
- A aba Corpo mostra peso, massa muscular esquelética, gordura (%), massa de gordura, massa livre de gordura, água, IMC e metabolismo basal. Cada medida tem uma barra com a medição anterior como "sombra", além da variação. Os gráficos de peso, músculo e gordura usam o eixo de datas real e a média do dia quando há mais de uma medição.
- Medições fora do padrão (antes das 5h ou a partir das 10h) ficam marcadas e fora das barras e dos gráficos; "Mostrar todas" inclui de volta, e cada medição pode ser corrigida à mão (Medições do relógio › abrir › Considerar dentro / Marcar como fora do padrão).
- Cintura (fita): registro em centímetros na aba Corpo, com barra comparando com a medida anterior, gráfico e relação cintura/altura. Fica salvo junto das pesagens (origem "fita").
- Pesagens antigas (manuais ou da balança por Bluetooth) ficam guardadas em "Registros anteriores", fora dos gráficos. A leitura da balança por Bluetooth foi removida na versão 2.3.
- Lembrete: depois de 7 dias sem importar (mude para 14, 30 ou desligado em Ajustes), aparece um aviso no Início e no Corpo para sincronizar o relógio e importar.

## Sequência por semanas
- Meta semanal em Ajustes (2 a 7 dias de treino; padrão 5). Semana de segunda a domingo.
- A sequência conta semanas seguidas com a meta cumprida. Faltar num dia não quebra nada se a meta for batida até domingo; uma semana abaixo da meta zera.
- Medalhas por semanas seguidas: 1, 2, 4, 8, 12, 26 e 52.
- Na sessão, os campos de carga e repetições mostram em cinza o que você fez na mesma série da última vez.
- Academia: escolhida no topo da sessão (Selfit Golden, Selfit Saramanta ou Outra academia) e lembrada para a próxima. Em máquinas e polias, a referência e a evolução só comparam com a mesma academia; em peso livre (barra, halteres, barra fixa, terra romeno) valem em qualquer lugar.
- Drop: "Adicionar drop" cria uma linha ↳ ligada à série anterior. Drops aparecem no histórico, mas não contam como série.
- Séries do treino: se você fizer mais séries do que o modelo, o modelo passa a ter esse número. Se fizer menos, só diminui quando o exercício for concluído.

## Publicar uma atualização
Ao alterar qualquer arquivo, aumente `VERSAO` em `sw.js` para o celular baixar a nova versão.

O SDK do Firebase vem do CDN oficial (versão fixa 10.12.2) e a configuração está em `firebase-config.js`.

Fontes: Barlow e Barlow Condensed (SIL Open Font License, ver `fonts/OFL.txt`).
