Scripts gerais que pertence ao jogo todo.

# DIÁLOGO DO NPC
```C#
void Start() { }

    void Update()
    {
        // Verifica se a tecla F é pressionada e se o NPC está pronto para falar
        if (Input.GetKeyDown(KeyCode.F) && readyToSpeak)
        {
            if (!startDialogue)
            {
                StartDialogue(); // Inicia o diálogo se ainda não tiver iniciado
            }
            else if (dialogueText.text == dialogueNpc[dialogueIndex])
            {
                NextDialogue(); // Avança para o próximo diálogo se o texto atual for exibido completamente
            }
        }
    }

    void NextDialogue()
    {
        dialogueIndex++; // Avança para o próximo índice de diálogo
        if (dialogueIndex < dialogueNpc.Length)
        {
            StartCoroutine(ShowDialogue()); // Mostra o próximo diálogo
        }
        else
        {
            // Fecha o painel de diálogo e reseta o estado
            txtAviso2.SetActive(true);
            txtNomeMarinha.SetActive(true);
            animator.SetTrigger("fechou");
            painelAviso.SetActive(true);
            startDialogue = true;
            dialogueIndex = 0;
        }
    }

    public void StartDialogue()
    {
        seta.SetActive(false);
        txtFParaInteragir.SetActive(false);
        txtNomeMarinha.SetActive(false);
        txtAviso1.SetActive(false);
        painelAviso.SetActive(false);

        nameNpc.text = nameNpcString; // Define o nome do NPC
        imageNpc.sprite = spriteNpc; // Define a imagem do NPC
        startDialogue = true; // Marca o diálogo como iniciado
        dialogueIndex = 0; // Reseta o índice do diálogo
        dialoguePanel.SetActive(true); // Ativa o painel de diálogo
        StartCoroutine(ShowDialogue()); // Inicia a exibição do diálogo
    }

    IEnumerator ShowDialogue()
    {
        dialogueText.text = ""; // Limpa o texto do diálogo

        // Exibe o texto do diálogo letra por letra
        foreach (char letter in dialogueNpc[dialogueIndex])
        {
            dialogueText.text += letter; // Adiciona uma letra ao texto
            yield return new WaitForSeconds(segundosletras); // Aguarda um intervalo de tempo
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            readyToSpeak = true; // Permite que o jogador fale com o NPC

            if (!startDialogue)
            {
                txtFParaInteragir.SetActive(true);
            }
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            readyToSpeak = false; // Impede que o jogador fale com o NPC

            if (!startDialogue)
            {
                txtFParaInteragir.SetActive(false);
            }
        }
    }
}
```
Esse script implementa um sistema de diálogo entre o jogador e um NPC, onde o jogador pode interagir ao pressionar a tecla "F". O método Update() monitora se a tecla é pressionada e verifica se o NPC está pronto para falar, controlado pela variável readyToSpeak. Se o diálogo ainda não começou, o método StartDialogue() é chamado, inicializando o painel de diálogo, exibindo o nome e a imagem do NPC, e configurando o texto do diálogo para ser exibido progressivamente letra por letra através da coroutine ShowDialogue(). Quando o jogador já está no meio do diálogo e pressiona "F", o script avança para o próximo texto com o método NextDialogue(). Esse método verifica se ainda há mais falas no array dialogueNpc e, caso contrário, finaliza o diálogo, reiniciando os estados e desativando o painel.

A interação é controlada pelos métodos OnTriggerEnter() e OnTriggerExit(), que verificam se o jogador está dentro da área de interação do NPC usando colisores. Quando o jogador entra na área, readyToSpeak é definido como verdadeiro e uma mensagem visual indicando que é possível interagir (txtFParaInteragir) é ativada. Ao sair da área, essas condições são revertidas, impedindo a interação. O diálogo é exibido progressivamente, com cada letra aparecendo uma após a outra, criando um efeito de digitação visual, com controle de velocidade através da variável segundosletras. Se o jogador conclui todas as falas disponíveis, animações de encerramento do painel são ativadas, e o estado inicial do diálogo é restaurado, permitindo futuras interações.

# PAUSAR E SENSIBILIDADE CÂMERA
```C#
pausar e sens camera
void Start()
    {
                Time.timeScale = 1;

        // Encontra todos os objetos com a tag "Player", mesmo que desativados
        GameObject[] allPlayers = Resources.FindObjectsOfTypeAll<GameObject>();
        foreach (GameObject obj in allPlayers)
        {
            if (obj.CompareTag("Player"))
            {
                Movimento2 mov2 = obj.GetComponent<Movimento2>();
                if (mov2 != null)
                {
                    movimento2List.Add(mov2);
                }
            }
        }

        // Encontra todas as câmeras com a tag "MainCamera", mesmo que desativadas
        Camera[] allCameras = Resources.FindObjectsOfTypeAll<Camera>();
        foreach (Camera cam in allCameras)
        {
            if (cam.CompareTag("MainCamera"))
            {
                CameraFollow camFollow = cam.GetComponent<CameraFollow>();
                if (camFollow != null)
                {
                    camerasFollow.Add(camFollow);
                }
            }
        }

        float sensibilidadeSalva = PlayerPrefs.GetFloat("Sensibilidade", 5f);
        sliderSensibilidade.value = sensibilidadeSalva;
        AtualizarTextoSensibilidade(sensibilidadeSalva);
        AtualizarSensibilidadeCamera(sensibilidadeSalva);
        sliderSensibilidade.onValueChanged.AddListener(AtualizarSensibilidadeCamera);
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape) && podePausar)
        {
            if (jogoPausado)
            {
                DespausarJogo();
            }
            else
            {
                PausarJogo();
            }
        }
    }

    void PausarJogo()
    {
        Time.timeScale = 0;
        telapause.SetActive(true);
        jogoPausado = true;

        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
    }

    public void DespausarJogo()
    {
        Time.timeScale = 1;
        telapause.SetActive(false);
        jogoPausado = false;

        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }

    void AtualizarSensibilidadeCamera(float valor)
    {
        foreach (var mov2 in movimento2List)
        {
            mov2.rotationSpeed = valor * 3f;
        }

        foreach (var camFollow in camerasFollow)
        {
            camFollow.rotationSpeed = valor * 0.66f;
        }

        AtualizarTextoSensibilidade(valor);
        PlayerPrefs.SetFloat("Sensibilidade", valor);
        PlayerPrefs.Save();
    }

    void AtualizarTextoSensibilidade(float valor)
    {
        textoSensibilidade.text = "Sensibilidade: " + valor.ToString("F1");
    }

```
Este script gerencia a funcionalidade de pausa do jogo e permite ajustar dinamicamente a sensibilidade da câmera e do movimento do jogador. Ao iniciar, o script configura o jogo para rodar normalmente (Time.timeScale = 1) e localiza todos os objetos com as tags "Player" e "MainCamera", mesmo que estejam desativados. Para cada objeto encontrado, ele verifica se possui os componentes Movimento2 ou CameraFollow e os adiciona às listas correspondentes (movimento2List e camerasFollow). Além disso, o script recupera o valor de sensibilidade salvo anteriormente em PlayerPrefs, atualiza o slider de sensibilidade e os textos associados, e adiciona um ouvinte para atualizar a sensibilidade sempre que o valor do slider for alterado.

No método Update, o script verifica se a tecla Escape foi pressionada e se a pausa é permitida (podePausar). Se o jogo estiver pausado, ele chama o método DespausarJogo; caso contrário, chama PausarJogo. O método PausarJogo define Time.timeScale como 0, exibindo a tela de pausa e alterando o estado do cursor para visível e desbloqueado. O método DespausarJogo restaura Time.timeScale para 1, oculta a tela de pausa e altera o estado do cursor para invisível e bloqueado.

O método AtualizarSensibilidadeCamera ajusta a sensibilidade do movimento do jogador e da câmera com base no valor fornecido, atualizando os textos correspondentes e salvando o novo valor em PlayerPrefs. O método AtualizarTextoSensibilidade atualiza o texto exibido na interface para refletir o valor atual da sensibilidade.

Esse conjunto de funcionalidades proporciona ao jogador controle sobre a sensibilidade dos controles e a capacidade de pausar o jogo conforme necessário, melhorando a experiência de jogo.

# VERIFICAR PROGRESSO DO JOGADOR NO JOGO
```C#
verificarprogresso do jogador
public void VerificarProgresso()
    {
        // Resetar o estado dos objetos antes de verificar o progresso
        ResetarObjetos();

        if (
            PlayerPrefs.GetInt(PredioCompletadoKey, 0) == 0
            && PlayerPrefs.GetInt(TutorialCompletadoKey, 0) == 0
        )
        {
            InicioJogo();
            return;
        }
        if (PlayerPrefs.GetInt(TutorialCompletadoKey, 0) == 1)
        {
            Começar();
            return;
        }

        if (PlayerPrefs.GetInt(TavernaCompletadaKey, 0) == 0)
        {
            StartCoroutine(TavernaDesbloqueada());
            return;
        }

        if (PlayerPrefs.GetInt(CassinoCompletadoKey, 0) == 0)
        {
            StartCoroutine(CassinoDesbloqueado());
            return;
        }

        StartCoroutine(CasaraoDesbloqueado());
    }

    // Método para resetar o estado dos objetos
    private void ResetarObjetos()
    {
        // Desative todos os objetos que são ativados por progresso
        martinha1.SetActive(false);
        martinha2.SetActive(false);
        martinha3.SetActive(false);
        martinha4.SetActive(false);

        telaRonaldinho.SetActive(false);
        telaRivaldinho.SetActive(false);
        telaRomarinho.SetActive(false);
        telaTodos.SetActive(false);

        ronaldinhoAnda.SetActive(false);
        ronaldinhoAtor.SetActive(true);

        rivaldinhoAnda.SetActive(false);
        rivaldinhoAtor.SetActive(true);

        romarinhoAnda.SetActive(false);
        romarinhoAtor.SetActive(true);

        cassino.SetActive(false);
        taverna.SetActive(false);
        casarao.SetActive(false);
    }

    // Inicia o jogo com a cutscene
    public void InicioJogo()
    {
        Invoke("PodeAndar", (float)cutsceneInicial.duration);
        Invoke("Tutorial", (float)cutsceneInicial.duration);
        Debug.Log("Metodo chamado InicioJogo e não completou fases");
        martinha1.SetActive(true);
        GOCutsceneInicial.SetActive(true);
        cutsceneInicial.Play();
    }

    // Desbloqueia a Taverna
    public IEnumerator TavernaDesbloqueada()
    {
        Debug.Log("Metodo chamado TavernaDesbloqueada e fase1 predio completada");
        cutsceneTaverna.Play();
        taverna.SetActive(true);
        martinha2.SetActive(true);
        telaRivaldinho.SetActive(true);
        rivaldinhoAnda.SetActive(true);
        rivaldinhoAtor.SetActive(false);
        GOCutsceneInicial.SetActive(false);
        freeLookCamera.Follow = rivaldinhoAnda.transform;
        freeLookCamera.LookAt = rivaldinhoAnda.transform;

        yield return new WaitForSeconds((float)cutsceneTaverna.duration);
        controleSensibilidadeCamera.podePausar = true;
    }

    // Desbloqueia o Cassino
    public IEnumerator CassinoDesbloqueado()
    {
        Debug.Log("Metodo chamado CassinoDesbloqueado e fase2 taverna completada");

        cutsceneCassino.Play();
        cassino.SetActive(true);
        taverna.SetActive(true);
        martinha3.SetActive(true);
        telaRomarinho.SetActive(true);
        romarinhoAnda.SetActive(true);
        romarinhoAtor.SetActive(false);
        GOCutsceneInicial.SetActive(false);
        freeLookCamera.Follow = romarinhoAnda.transform;
        freeLookCamera.LookAt = romarinhoAnda.transform;

        yield return new WaitForSeconds((float)cutsceneCassino.duration);
        controleSensibilidadeCamera.podePausar = true;
    }

    // Desbloqueia o Casarão
    public IEnumerator CasaraoDesbloqueado()
    {
        Debug.Log("Metodo chamado CasaraoDesbloqueado e fase3 taverna completada");
        cutsceneCasarao.Play();
        casarao.SetActive(true);
        taverna.SetActive(true);
        cassino.SetActive(true);
        martinha4.SetActive(true);
        telaTodos.SetActive(true);
        ronaldinhoAnda.SetActive(true);
        ronaldinhoAtor.SetActive(false);
        GOCutsceneInicial.SetActive(false);
        freeLookCamera.Follow = ronaldinhoAnda.transform;
        freeLookCamera.LookAt = ronaldinhoAnda.transform;

        yield return new WaitForSeconds((float)cutsceneCasarao.duration);
        controleSensibilidadeCamera.podePausar = true;
    }

    public void PodeAndar()
    {
        ronaldinhoAnda.SetActive(true);
        ronaldinhoAtor.SetActive(false);
        telaRonaldinho.SetActive(true);
    }

    public void Começar()
    {
        martinha1.SetActive(true);
        controleSensibilidadeCamera.podePausar = true;
        PodeAndar();
        PlayerPrefs.SetInt("TutorialCompletado", 2);
    }

    public void Tutorial()
    {
        paineltutorial.SetActive(true);
        Cursor.lockState = CursorLockMode.None;
        Cursor.visible = true;
        Time.timeScale = 0;
    }

    public void ChamarCorrotinaTutorial()
    {
        StartCoroutine(MudarFase());
    }

    public IEnumerator MudarFase()
    {
        Time.timeScale = 1;
        fade.SetTrigger("fechar");
        paineltutorial.SetActive(false);
        yield return new WaitForSeconds(2f);
        SceneManager.LoadScene("Tutorial"); // Carrega a cena "Casarao"
    }

```
O código acima gerencia o progresso do jogador e o desbloqueio de diferentes fases ou áreas do jogo, incluindo cutscenes e transições entre elas.

O método VerificarProgresso é chamado para verificar em que ponto do jogo o jogador está, com base nos dados salvos no PlayerPrefs. Ele começa com a verificação do estado de progresso de várias fases e desencadeia ações conforme o progresso do jogador:

Se o jogador não completou o prédio ou o tutorial, o método chama InicioJogo e reinicia o estado do jogo com a cutscene inicial.
Se o tutorial foi completado, o método chama Começar, o que indica que o tutorial foi finalizado e o jogador pode prosseguir.
Se a taverna não foi completada, uma corrotina (TavernaDesbloqueada) é iniciada para desbloquear a taverna, tocando a cutscene e alterando o estado dos objetos e da câmera.
O mesmo processo ocorre para o cassino e o casarão, com cada fase desbloqueada após a anterior ser completada, ativando objetos e ajustando a câmera de acordo com o personagem que está na fase.
O método ResetarObjetos é responsável por desativar todos os objetos que são ativados à medida que o jogador avança no jogo, garantindo que o estado do jogo esteja limpo antes de atualizar.

A inicialização do jogo e a transição entre as fases também são feitas com o uso de cutscenes, que são controladas através de métodos como InicioJogo, TavernaDesbloqueada, CassinoDesbloqueado e CasaraoDesbloqueado. Esses métodos ativam os objetos e mudam o estado da câmera para acompanhar o personagem correto.

O método Tutorial exibe o tutorial do jogo, pausando o tempo e permitindo que o jogador veja as instruções. Uma corrotina chamada MudarFase é usada para carregar a cena do tutorial quando o jogador está pronto.

Por fim, o código também permite que o jogador comece a andar apenas após o término das cutscenes, como configurado nos métodos PodeAndar e Começar.

Em resumo, o código organiza a progressão do jogo, gerenciando quais áreas e interações são desbloqueadas com base no progresso do jogador e controlando a exibição de cutscenes e alterações de estado dos objetos do jogo.

# PASSAR HISTÓRIAS EM QUADRINHOS
```C#
passar quadrinhos
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class Quadrinhos : MonoBehaviour
{
    public List<CanvasGroup> quadrinhosCanvasGroups; // Lista de CanvasGroups dos quadrinhos
    public float fadeDuration = 1.0f; // Duração do fade
    private int indiceAtual = 0; // Índice do quadrinho atual
    public Animator animatorFade;
    public GameObject telas;
    public GameObject quadrinhos;

    private void Start()
    {
        // Configura todos os quadrinhos como invisíveis, exceto o primeiro
        for (int i = 0; i < quadrinhosCanvasGroups.Count; i++)
        {
            quadrinhosCanvasGroups[i].alpha = (i == 0) ? 1.0f : 0.0f;
            quadrinhosCanvasGroups[i].interactable = (i == 0);
            quadrinhosCanvasGroups[i].blocksRaycasts = (i == 0);
        }
    }

    // Método para iniciar a história em quadrinhos
    public void IniciarQuadrinhos()
    {
        indiceAtual = 0;
        StartCoroutine(IniciarSequenciaQuadrinhos());
    }

    private IEnumerator IniciarSequenciaQuadrinhos()
    {
        // Ativa o trigger "fechar" e espera 2 segundos antes de iniciar o primeiro quadrinho
        animatorFade.SetTrigger("fechar");
        yield return new WaitForSeconds(2f);
        telas.SetActive(false);
        quadrinhos.SetActive(true);
        yield return new WaitForSeconds(0.1f);

        animatorFade.SetTrigger("abrir");

        // Começa a exibição do primeiro quadrinho
        yield return StartCoroutine(FadeIn(quadrinhosCanvasGroups[indiceAtual]));
    }

    private void Update()
    {
        // Avança para o próximo quadrinho ao pressionar a tecla F
        if (Input.GetKeyDown(KeyCode.F) && indiceAtual < quadrinhosCanvasGroups.Count - 1)
        {
            StartCoroutine(
                FadeOutIn(
                    quadrinhosCanvasGroups[indiceAtual],
                    quadrinhosCanvasGroups[indiceAtual + 1]
                )
            );
            indiceAtual++;
        }
        // Ao chegar no último, troca para a próxima cena
        else if (Input.GetKeyDown(KeyCode.F) && indiceAtual == quadrinhosCanvasGroups.Count - 1)
        {
            StartCoroutine(TrocarCena());
        }
    }

    private IEnumerator FadeOutIn(CanvasGroup telaFechar, CanvasGroup telaAbrir)
    {
        yield return StartCoroutine(FadeOut(telaFechar));
        yield return StartCoroutine(FadeIn(telaAbrir));
    }

    private IEnumerator FadeOut(CanvasGroup canvasGroup)
    {
        float startAlpha = canvasGroup.alpha;
        for (float t = 0; t < fadeDuration; t += Time.deltaTime)
        {
            canvasGroup.alpha = Mathf.Lerp(startAlpha, 0, t / fadeDuration);
            yield return null;
        }
        canvasGroup.alpha = 0;
        canvasGroup.interactable = false;
        canvasGroup.blocksRaycasts = false;
    }

    private IEnumerator FadeIn(CanvasGroup canvasGroup)
    {
        float startAlpha = canvasGroup.alpha;
        canvasGroup.interactable = true;
        canvasGroup.blocksRaycasts = true;
        for (float t = 0; t < fadeDuration; t += Time.deltaTime)
        {
            canvasGroup.alpha = Mathf.Lerp(startAlpha, 1, t / fadeDuration);
            yield return null;
        }
        canvasGroup.alpha = 1;
    }

    public IEnumerator TrocarCena()
    {
        PlayerPrefs.DeleteAll();
        Debug.Log("PlayerPrefs resetado no Build.");
        animatorFade.SetTrigger("fechar");
        yield return new WaitForSeconds(2f);
        SceneManager.LoadScene("CenaInicial");
    }
}
```
O código gerencia a sequência de exibição de quadrinhos em uma cena. No início, ele configura todos os quadrinhos como invisíveis, exceto o primeiro, usando a lista de `CanvasGroups`. O método `IniciarQuadrinhos` inicia a exibição da sequência, desativando a tela inicial e ativando a dos quadrinhos, com transições de fade para dar um efeito suave. A cada pressionamento de `F`, o código avança para o próximo quadrinho com outro fade, e quando chega ao último quadrinho, o método `TrocarCena` é chamado para limpar os dados do jogador com `PlayerPrefs.DeleteAll()`, aguarda a transição de fade e carrega a cena "CenaInicial".


