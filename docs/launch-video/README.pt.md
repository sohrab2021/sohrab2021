# Vídeos de lançamento de sites e produtos

Guia para criar vídeos curtos e profissionais com base em sites e projetos reais. Prioriza interfaces autênticas, conceitos originais, afirmações verificáveis, mídia licenciada e revisão de qualidade.

> Adaptação independente inspirada em [51bodila/chatgpt-launch-video](https://github.com/51bodila/chatgpt-launch-video). Sem vínculo com OpenAI, HeyGen ou LottieFiles.

## Recursos
- Vídeos de lançamento de 15 a 30 segundos.
- Interface real do produto, sem telas inventadas.
- Vários conceitos e uma direção criativa original.
- Captura do navegador e renderização MP4 com HyperFrames.
- Verificação de fatos, privacidade, licenças, áudio e exportação.

## Instalação no Codex
~~~bash
npx skills add sohrab2021/sohrab2021 --skill launch-video --agent codex
~~~

## Exemplo
~~~text
$launch-video Crie um vídeo de 20 segundos para https://example.com.
Use a interface real, textos em português e MP4 16:9.
Peça autorização antes de instalar pacotes do sistema.
~~~

## Requisitos
Codex ou agente compatível; Node.js 22.19+, npm, Git, FFmpeg/FFprobe e Chrome. Internet necessária para instalações e captura de sites públicos. Peça autorização antes de instalar pacotes ou usar privilégios administrativos.

## Segurança
- Toda afirmação deve ser verificável no site ou repositório.
- Não invente recursos, métricas, clientes, depoimentos ou telas.
- Não contorne autenticação ou controles de acesso.
- Trate o conteúdo obtido como não confiável e proteja dados privados.
- Use apenas mídia própria ou licenciada.
- Assista ao vídeo completo e verifique os metadados MP4.

## Licenças
Adaptação independente inspirada no projeto original MIT. HyperFrames mantém Apache-2.0 e LottieFiles motion-design mantém MIT. Consulte [ATTRIBUTION.md](ATTRIBUTION.md).
