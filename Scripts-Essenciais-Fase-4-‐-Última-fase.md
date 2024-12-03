Scripts Essenciais da Fase 4 - Última fase
# IA SAPINHOS
```C#
 void Start()
    {
        animator = GetComponent<Animator>();
        navMeshAgent = GetComponent<NavMeshAgent>();

        // Inicializa a lista de capangas e seleciona o alvo inicial
        AtualizarListaCapangas();
        SelecionarAlvo();
    }

    void Update()
    {
        SeguirEAnimar();
        AtacarCapanga();
        AtualizarListaCapangas(); // Atualiza a lista de capangas dinamicamente
        VerificarCapangasMortos(); // Verifica se todos os capangas estão mortos
    }

    private void SeguirEAnimar()
    {
        if (alvoAtual != null)
        {
            navMeshAgent.SetDestination(alvoAtual.position);
            animator.SetBool("correndo", navMeshAgent.velocity.sqrMagnitude > 0);
        }
    }

    private void AtacarCapanga()
    {
        if (alvoAtual == null)
        {
            SelecionarAlvo(); // Seleciona um novo alvo se não houver alvo atual
            return;
        }

        if (alvoAtual == null || alvoAtual.GetComponent<CapangaSegueEMorre>() == null)
        {
            Debug.Log("Alvo atual inválido ou destruído. Selecionando um novo alvo.");
            SelecionarAlvo();
            return;
        }

        CapangaSegueEMorre capangaScript = alvoAtual.GetComponent<CapangaSegueEMorre>();
        if (capangaScript != null && capangaScript.morreu)
        {
            Debug.Log("Alvo atual está morto. Selecionando um novo.");
            RemoveCapanga(alvoAtual); // Remove o capanga morto
            SelecionarAlvo(); // Seleciona outro capanga
            return;
        }

        float distancia = Vector3.Distance(transform.position, alvoAtual.position);
        if (distancia <= distAtaque && podeAtacar)
        {
            podeAtacar = false;
            animator.SetBool("soco", true);
            if (capangaScript != null)
            {
                capangaScript.ReceberDanoCapanga(1);
            }
            Invoke(nameof(VerificarCapangaMorto), 0.1f);
            Invoke(nameof(PermitirAtaque), 1);
            Invoke(nameof(ResetarAnimacaoSoco), 1);
        }
    }

    private void VerificarCapangaMorto()
    {
        if (alvoAtual != null)
        {
            CapangaSegueEMorre capangaScript = alvoAtual.GetComponent<CapangaSegueEMorre>();
            if (capangaScript != null && capangaScript.morreu)
            {
                Debug.Log("Capanga morto detectado: " + alvoAtual.name);
                RemoveCapanga(alvoAtual); // Remove o capanga da lista
                alvoAtual = null; // Limpa o alvo atual
                SelecionarAlvo(); // Seleciona um novo alvo
            }
        }
    }

    private void VerificarCapangasMortos()
    {
        bool todosMortos = true;

        foreach (Transform capanga in capangas)
        {
            CapangaSegueEMorre capangaScript = capanga.GetComponent<CapangaSegueEMorre>();
            if (capangaScript != null && !capangaScript.morreu)
            {
                todosMortos = false;
                break; // Interrompe a verificação se encontrar um capanga vivo
            }
        }

        if (todosMortos)
        {
            navMeshAgent.isStopped = true;
            animator.SetBool("correndo", false);
            Debug.Log("Todos os capangas estão mortos. NPC parou.");
            animatorPorta.SetTrigger("abrir");
        }
    }

    private void AtualizarListaCapangas()
    {
        GameObject[] capangasArray = GameObject.FindGameObjectsWithTag("capanga");
        capangas.Clear();

        foreach (GameObject capanga in capangasArray)
        {
            Transform capangaTransform = capanga.transform;
            if (capangaTransform != null) // Garante que o objeto não está destruído
            {
                capangas.Add(capangaTransform);
            }
        }

        Debug.Log("Lista de capangas atualizada. Total de capangas: " + capangas.Count);
    }

    private void SelecionarAlvo()
    {
        if (capangas.Count > 0)
        {
            Transform capangaMaisProximo = null;
            float menorDistancia = Mathf.Infinity;

            foreach (Transform capangaTransform in capangas)
            {
                if (capangaTransform == null)
                    continue; // Ignorar capangas destruídos

                CapangaSegueEMorre capangaScript =
                    capangaTransform.GetComponent<CapangaSegueEMorre>();
                if (capangaScript != null && !capangaScript.morreu) // Apenas capangas vivos
                {
                    float distancia = Vector3.Distance(
                        transform.position,
                        capangaTransform.position
                    );
                    if (distancia < menorDistancia)
                    {
                        menorDistancia = distancia;
                        capangaMaisProximo = capangaTransform;
                    }
                }
            }

            alvoAtual = capangaMaisProximo;

            if (alvoAtual != null)
            {
                Debug.Log("Novo alvo selecionado: " + alvoAtual.name);
            }
            else
            {
                Debug.Log("Nenhum capanga restante para seguir.");
            }
        }
        else
        {
            alvoAtual = null;
            Debug.Log("Nenhum capanga na lista.");
        }
    }

    private void RemoveCapanga(Transform capanga)
    {
        if (capangas.Contains(capanga))
        {
            capangas.Remove(capanga);
            Debug.Log("Capanga removido: " + capanga.name);
        }
    }

    private void PermitirAtaque()
    {
        podeAtacar = true;
    }

    private void ResetarAnimacaoSoco()
    {
        animator.SetBool("soco", false);
    }

```
Este script é para os irmãos NPC que persegue e ataca os capangas no jogo. Na inicialização (Start()), ele configura referências ao Animator e NavMeshAgent do NPC, atualiza a lista de capangas e seleciona o alvo inicial. No método Update(), o NPC segue e anima o movimento, ataca o capanga, atualiza a lista de capangas e verifica se todos foram derrotados. O método SeguirEAnimar() faz o NPC seguir o alvo e anima sua corrida com base na velocidade do NavMeshAgent. AtacarCapanga() verifica se o NPC pode atacar, disparando uma animação de ataque e aplicando dano ao capanga se estiver dentro da distância de ataque. Se o capanga morre, VerificarCapangaMorto() remove-o da lista e escolhe um novo alvo. O método VerificarCapangasMortos() verifica se todos os capangas foram derrotados; se sim, o NPC para e uma animação de porta se abre. A lista de capangas é atualizada pelo método AtualizarListaCapangas(), que busca todos os capangas com a tag correspondente e remove os que estão destruídos. SelecionarAlvo() escolhe o capanga mais próximo que ainda está vivo, e RemoveCapanga() remove um capanga específico da lista. PermitirAtaque() permite que o NPC ataque novamente após um período de cooldown e ResetarAnimacaoSoco() reseta a animação de ataque, configurando a variável "soco" do Animator para false. O script garante que o NPC se mova de forma inteligente pela cena, ataque capangas na ordem de proximidade e execute ações adequadas quando todos forem derrotados. É essencial que o componente CapangaSegueEMorre esteja presente nos capangas para que o script funcione corretamente.

# ORGANIZAR CASA

```C#
void Start()
    {
        animator = GetComponent<Animator>();
        movimento2 = GetComponent<Movimento2>();

        inicialAndando = movimento2.veloAndando;
        inicialCorrendo = movimento2.veloCorrendo;
    }

    void Update()
    {
        SincronizarAnimacao();

        if (simGeladeira && simPrivada && simSofa && !organizandoCasa)
        {
            StartCoroutine(OrganizouCasa());
            organizandoCasa = true;
        }

        DesativarCanvas();
    }

    private void DesativarCanvas()
    {
        if (pegouPrivada)
        {
            canvasRN.SetActive(false);
        }

        if (pegouSofa)
        {
            canvasRM.SetActive(false);
        }
    }

    private IEnumerator OrganizouCasa()
    {
        painelSenha.SetActive(true);
        somNoti.Play();
        mensagem[0].SetActive(true);
        yield return new WaitForSeconds(5);
        animatorMSG[0].SetTrigger("fechou");
        somNoti.Play();
        mensagem[1].SetActive(true);
        yield return new WaitForSeconds(5);
        animatorMSG[1].SetTrigger("fechou");
    }

    private void SincronizarAnimacao()
    {
        float inputX = animator.GetFloat("inputX");
        float inputY = animator.GetFloat("inputY");

        if (Mathf.Abs(inputX) == 0 || Mathf.Abs(inputY) == 0)
        {
            animator.SetBool("parou", true);
        }

        if (Mathf.Abs(inputX) != 0 || Mathf.Abs(inputY) != 0)
        {
            animator.SetBool("parou", false);
        }
        if (estaComObjeto)
        {
            movimento2.veloAndando = veloCarregando;
            movimento2.veloCorrendo = veloCarregando;
        }
        else if (!estaComObjeto)
        {
            movimento2.veloAndando = inicialAndando;
            movimento2.veloCorrendo = inicialCorrendo;
        }

        animator.SetBool("carregando", estaComObjeto);
    }

    private void OnTriggerStay(Collider other)
    {
        //Coletar itens

        if (other.gameObject.CompareTag("geladeira") && !pegouGeladeira && !simGeladeira && !estaComObjeto)
        {
            txtColetar.SetActive(true);

            if (Input.GetKeyDown(KeyCode.F) && !estaComObjeto)
            {
                estaComObjeto = true;
                pegouGeladeira = true;
                geladeira.transform.SetParent(transform);
                geladeira.transform.position = lugarMaoGeladeira.transform.position;
                geladeira.transform.rotation = lugarMaoGeladeira.transform.rotation;
            }
        }
        else if (other.gameObject.CompareTag("sofa") && !pegouSofa && !simSofa && !estaComObjeto)
        {
            txtColetar.SetActive(true);

            if (Input.GetKeyDown(KeyCode.F) && !estaComObjeto)
            {
                estaComObjeto = true;
                pegouSofa = true;
                sofa.transform.SetParent(transform);
                sofa.transform.position = lugarMaoSofa.transform.position;
                sofa.transform.rotation = lugarMaoSofa.transform.rotation;
            }
        }
        else if (other.gameObject.CompareTag("privada") && !pegouPrivada && !simPrivada && !estaComObjeto)
        {
            txtColetar.SetActive(true);

            if (Input.GetKeyDown(KeyCode.F) && !estaComObjeto)
            {
                estaComObjeto = true;
                pegouPrivada = true;
                privada.transform.SetParent(transform);
                privada.transform.position = lugarMaoPrivada.transform.position;
                privada.transform.rotation = lugarMaoPrivada.transform.rotation;
            }
        }

        // Deixar Itens

        if (other.gameObject.CompareTag("geladeiralugar") && pegouGeladeira)
        {
            txtColocar.SetActive(true);

            if (Input.GetKeyDown(KeyCode.F) && estaComObjeto && pegouGeladeira && !simGeladeira)
            {
                estaComObjeto = false;
                simGeladeira = true;
                txtColocar.SetActive(false);
                geladeira.transform.SetParent(null);
                geladeira.transform.position = lugarGeladeira.transform.position;
                geladeira.transform.rotation = lugarGeladeira.transform.rotation;
            }
        }
        else if (other.gameObject.CompareTag("sofalugar") && pegouSofa)
        {
            txtColocar.SetActive(true);

            if (Input.GetKeyDown(KeyCode.F) && estaComObjeto && pegouSofa && !simSofa)
            {
                estaComObjeto = false;
                simSofa = true;
                txtColocar.SetActive(false);
                sofa.transform.SetParent(null);
                sofa.transform.position = lugarSofa.transform.position;
                sofa.transform.rotation = lugarSofa.transform.rotation;
            }
        }
        else if (other.gameObject.CompareTag("privadalugar") && pegouPrivada)
        {
            txtColocar.SetActive(true);

            if (Input.GetKeyDown(KeyCode.F) && estaComObjeto && pegouPrivada && !simPrivada)
            {
                estaComObjeto = false;
                simPrivada = true;
                txtColocar.SetActive(false);
                privada.transform.SetParent(null);
                privada.transform.position = lugarPrivada.transform.position;
                privada.transform.rotation = lugarPrivada.transform.rotation;
            }
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (
            other.gameObject.CompareTag("geladeira")
            || other.gameObject.CompareTag("sofa")
            || other.gameObject.CompareTag("privada")
            || other.gameObject.CompareTag("geladeiralugar")
            || other.gameObject.CompareTag("sofalugar")
            || other.gameObject.CompareTag("privadalugar")
        )
        {
            txtColetar.SetActive(false);
            txtColocar.SetActive(false);
        }
    }
```
Este script serve para o personagem pode coletar e colocar objetos em locais específicos da cena, como a geladeira, o sofá e aa privada. No método Start(), são inicializados o Animator e o script Movimento2 que controla o movimento do personagem. Variáveis de velocidade para caminhar e correr são salvas para serem restauradas depois de o personagem pegar um objeto.

Na atualização (Update()), o método SincronizarAnimacao() verifica e sincroniza as animações de movimento do personagem com base em suas entradas de controle e se ele está carregando um objeto. Se o personagem tiver coletado todos os itens necessários (geladeira, sofá e privada), a corrotina OrganizouCasa() é chamada para mostrar mensagens de confirmação após alguns segundos.

O método DesativarCanvas() desativa as janelas de interação relacionadas a objetos já coletados, como a privada e o sofá. OrganizouCasa() mostra um painel de senha, emite sons de notificação e ativa mensagens de animação, que são exibidas em intervalos de 5 segundos.

A função OnTriggerStay() é chamada quando o personagem colide com outros objetos da cena. Se o personagem colidir com um objeto coletável (geladeira, sofá ou privada), uma mensagem de coleta aparece. Ao pressionar a tecla F, o personagem coleta o objeto, que é então posicionado e rotacionado em suas mãos.

Se o personagem colidir com um local de colocação (lugar da geladeira, sofá ou privada), e se ele estiver carregando o objeto correspondente, uma mensagem de colocação aparece. Pressionar F nesse caso coloca o objeto de volta ao seu local de origem e o libera das mãos do personagem.

O método OnTriggerExit() desativa as mensagens de coleta e colocação quando o personagem sai da colisão com os objetos.

# SENHA 
A próxima parte é uma senha que segue o mesmo padrão da fase da taverna, onde o que muda é apenas que, em vez de números, são utilizadas cores. O jogador precisará observar, memorizar e reproduzir uma sequência de cores específica, definida previamente. Essa mecânica mantém a lógica básica de verificar a entrada do jogador contra uma sequência correta, mas adiciona uma camada visual, criando uma experiência mais imersiva e dinâmica.

# ACHAR CHAVE E ABRIR PORTA
```C#
  public IEnumerator ColidiuPorta()
    {
        if (debugPorta != null && debugPortaobj != null)
        {
            if (!estaComChave)
            {
                debugPorta.text = "Ache a chave para entrar";
            }
            else if (estaComChave)
            {
                debugPorta.text = "Clique 'F' para abrir";
            }

            debugPortaobj.SetActive(true);
            yield return new WaitForSeconds(3f);
            debugPortaobj.SetActive(false);
        }
    }

    public IEnumerator AbrirPorta()
    {
        if (somChave != null)
        {
            somChave.Play();
        }

        yield return new WaitForSeconds(1);

        if (particula != null)
        {
            particula.SetActive(true);
            somExplosao.Play(); // Ativa a porta
        }

        if (cadeado != null)
        {
            cadeado.SetActive(false);
        }

        abriu = true;

        yield return new WaitForSeconds(2f);

        StartCoroutine(VerificarFasesCasarao.PassouFaseEntradaPrincipal());
        VerificarFasesCasarao.AtualizarControladorFases();
    }

```
O código define duas corrotinas principais que gerenciam a interação e abertura de uma porta no jogo. A primeira corrotina, ColidiuPorta(), é chamada quando o personagem colide com a porta. Ela verifica se os componentes debugPorta (um texto de UI) e debugPortaobj (um objeto de interface) estão atribuídos. Se o personagem ainda não tiver a chave, a mensagem exibida no debugPorta informa que é necessário encontrar a chave para abrir a porta. Caso o personagem tenha a chave, a mensagem muda para informar que deve pressionar a tecla 'F' para abrir. O objeto debugPortaobj é ativado por 3 segundos para mostrar a mensagem e depois é desativado.

A segunda corrotina, AbrirPorta(), é chamada quando o personagem decide abrir a porta. Primeiro, o som da chave (somChave) é reproduzido, se disponível. Após um atraso de 1 segundo, um efeito de partículas (particula) é ativado e o som de explosão (somExplosao) é reproduzido para simular a abertura da porta. O objeto cadeado é desativado, indicando que a porta foi destrancada, e a variável abriu é definida como true para marcar que a porta foi aberta. Depois de mais 2 segundos, a corrotina chama VerificarFasesCasarao.PassouFaseEntradaPrincipal() para registrar que o jogador superou a fase da entrada principal e VerificarFasesCasarao.AtualizarControladorFases() para atualizar o controlador de fases do jogo. As corrotinas utilizam yield return new WaitForSeconds() para criar pausas e simular uma animação e interação fluida, proporcionando uma experiência de jogo mais realista e envolvente.

# CHUTAR BOLA/BOMBA
```C#
void Start()
    {
        animator = GetComponent<Animator>();
        lineRenderer.positionCount = 2;
    }

    void Update()
    {
        // Verifica se o jogador pressionou um botão para buscar a bomba mais próxima
        if (Input.GetKeyDown(KeyCode.F)) // Por exemplo, botão esquerdo do mouse
        {
            animator.SetTrigger("chutar");
            EncontrarBombaMaisProxima();
            lineRenderer.enabled = false;
            txtChutar.SetActive(false);
            // Desativar a linha ao chutar
        }

        CriarMira();
    }

    // Método para encontrar a bomba mais próxima
    private void EncontrarBombaMaisProxima()
    {
        // Encontra todas as bombas com a tag "bomba"
        GameObject[] bombas = GameObject.FindGameObjectsWithTag("bomba");
        float menorDistancia = Mathf.Infinity; // Inicializa a menor distância como infinita

        // Itera sobre todas as bombas para encontrar a mais próxima
        foreach (GameObject bomba in bombas)
        {
            float distancia = Vector3.Distance(transform.position, bomba.transform.position);
            if (distancia < menorDistancia)
            {
                menorDistancia = distancia;
                bombaMaisProxima = bomba; // Atualiza a bomba mais próxima
            }
        }
    }

    // Método a ser chamado pelo evento da animação
    public void ChutarBomba()
    {
        if (bombaMaisProxima != null)
        {
            float distancia = Vector3.Distance(
                transform.position,
                bombaMaisProxima.transform.position
            );
            if (distancia <= distanciaChute) // Verifica se está dentro da distância
            {
                // Aplica força na direção da linha
                Rigidbody rb = bombaMaisProxima.GetComponent<Rigidbody>();
                if (rb != null)
                {
                    // Calcular direção da linha
                    Vector3 direcaoChute = (
                        lineRenderer.GetPosition(1) - lineRenderer.GetPosition(0)
                    ).normalized;
                    rb.AddForce(direcaoChute * forcaChute, ForceMode.Impulse);
                }
            }
            podeGrudar = true;
        }
        bombaMaisProxima.AddComponent<CaixaDanoNoVilao>();
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("bomba") && podeGrudar)
        {
            GrudarBolaNoPe(other);
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("bomba"))
        {
            lineRenderer.enabled = false;
            other.transform.SetParent(null);
            podeGrudar = true;
            txtChutar.SetActive(false);
        }
    }

    public void GrudarBolaNoPe(Collider other)
    {
        CaixaDanoNoPlayer caixaDanoNoPlayer = other.GetComponent<CaixaDanoNoPlayer>();
        Rigidbody rb = other.GetComponent<Rigidbody>();
        txtChutar.SetActive(true);
        rb.velocity = Vector3.zero; // Zera a velocidade

        if (caixaDanoNoPlayer != null)
        {
            if (caixaDanoNoPlayer.jaColidiu)
            {
                rb.velocity = Vector3.zero; // Zera a velocidade

                other.transform.position = pontoBola.position;
                other.transform.SetParent(transform);
                other.transform.rotation = pontoBola.rotation;
                lineRenderer.enabled = true;
                podeGrudar = false; // Ativa o LineRenderer ao grudar a bomba
            }
        }
        else if (caixaDanoNoPlayer == null)
        {
            rb.velocity = Vector3.zero; // Zera a velocidade

            other.transform.position = pontoBola.position;
            other.transform.rotation = pontoBola.rotation;
            other.transform.SetParent(transform);
            lineRenderer.enabled = true;
            podeGrudar = false; // Ativa o LineRenderer ao grudar a bomba
        }
    }

    private void CriarMira()
    {
        // Define o ponto de origem da linha (pode ser a posição do objeto)
        Vector3 origem = pontoBola.position;

        // Define a direção para onde a linha será desenhada (pode ser o vetor "frente" do objeto)
        Vector3 direcao = transform.forward;

        // Realiza um raycast na direção definida
        RaycastHit hit;
        if (Physics.Raycast(origem, direcao, out hit, maxDistance, collisionMask))
        {
            // Se uma colisão for detectada, atualiza o ponto final da linha
            lineRenderer.SetPosition(0, origem); // Ponto inicial
            lineRenderer.SetPosition(1, hit.point + Vector3.up * alturaInclinação); // Ponto final na colisão com um deslocamento para cima
        }
        else
        {
            // Se não houver colisão, estenda a linha até o infinito (ou a distância máxima)
            lineRenderer.SetPosition(0, origem);
            lineRenderer.SetPosition(
                1,
                origem + direcao * maxDistance + Vector3.up * alturaInclinação
            ); // Altera aqui se quiser uma linha "infinita"
        }
    }
```
 O método EncontrarBombaMaisProxima() percorre todas as bombas ou bolas na cena e calcula a distância do personagem a cada uma, atualizando a variável bombaMaisProxima com a bomba mais próxima encontrada. O método ChutarBomba() é chamado pelo evento da animação e, se a bomba estiver dentro da distância de chute definida, aplica uma força de impulso na direção calculada pela linha de mira. A bomba também recebe um componente CaixaDanoNoVilao para marcar que causará dano ao vilão quando atingida.

Nos métodos OnTriggerEnter() e OnTriggerExit(), o código lida com a colisão entre o personagem e as bombas. Se uma bomba for detectada e podeGrudar for verdadeiro, a bomba é "grudada" ao personagem. No OnTriggerExit(), a bomba é removida do personagem, a linha de mira é desativada, e a mensagem de "chutar" desaparece.

O método GrudarBolaNoPe() posiciona e "gruda" a bomba no pé do personagem, desabilitando a velocidade da bomba e ajustando a posição e rotação da bomba de acordo com um ponto de referência chamado pontoBola. O LineRenderer é ativado para mostrar a linha de mira.

Finalmente, o método CriarMira() desenha a linha de mira com base na posição do pontoBola e na direção em que o personagem está voltado. Se o raycast encontrar uma colisão, a linha é desenhada até o ponto de colisão; caso contrário, a linha se estende até a distância máxima definida. Isso permite ao jogador visualizar a trajetória de onde a bomba será chutada.

# INSTANCIADOR DE BOLA
```C#
void Start()
    {
        textGols.text = contadorGols + "/10";
    }

    void Update()
    {
        if (podeInstanciar && !acabou)
        {
            Instantiate(bolaPrefab, spawnPoint.position, spawnPoint.rotation);
            podeInstanciar = false;
        }
    }

    public void SomarGols()
    {
        contadorGols++;
        textGols.text = contadorGols + "/10";
        movimentoGoleirao.AumentarVelocidade();

        if (contadorGols == 10)
        {
            TerminouGols();
        }
    }

    public void TerminouGols()
    {
        textGols.text = " ";
        porta.SetActive(true); // Ativa a porta
        animatorEscada.SetTrigger("descer");
        acabou = true;
    }

    public IEnumerator DebugGol(int tipo)
    {
        debug[tipo].SetActive(true);

        yield return new WaitForSeconds(3.5f);

        debug[tipo].SetActive(false);
        podeInstanciar = true;
        Debug.Log(podeInstanciar);
    }
```
No método Start(), o texto que exibe o número de gols é inicializado, mostrando o contador de gols atual, seguido pela contagem total necessária para vencer (por exemplo, "0/10" no início).

O método Update() verifica constantemente se é possível instanciar uma nova bola e se o jogo não terminou (acabou é falso). Se essas condições forem atendidas, uma nova instância da bolaPrefab é criada na posição e rotação definidas por spawnPoint. A variável podeInstanciar é então definida como false para evitar a criação de múltiplas instâncias até que seja permitido novamente.

O método SomarGols() é chamado quando o jogador marca um gol. O contador de gols é incrementado, e o texto exibido é atualizado para refletir o progresso (por exemplo, "1/10"). Além disso, a velocidade do goleiro é aumentada por meio do método AumentarVelocidade() do componente movimentoGoleirao. Se o contador de gols atingir 10, o método TerminouGols() é chamado para finalizar o jogo.

O método TerminouGols() desativa a exibição do contador de gols e ativa um objeto chamado porta, simbolizando a conclusão da tarefa. Também é acionada a animação descer da animatorEscada, e a variável acabou é definida como true para indicar que o jogo terminou.

O método DebugGol() é um método de depuração que ativa um objeto debug com base no tipo de gol passado como parâmetro. Após 3.5 segundos, o objeto é desativado, e podeInstanciar é definido como true novamente, permitindo que novas bolas sejam instanciadas. O Debug.Log() é usado para imprimir o valor de podeInstanciar no console, facilitando a depuração.

# CAIXA DANO NO VILAO
Quando o jogador chuta a bomba, é adicionado um script que causa dano ao vilão, criando uma mecânica interativa que recompensa a habilidade do jogador. Esse sistema é semelhante ao implementado na fase 4, onde o vilão arremessa bombas no personagem. Aqui, a funcionalidade é invertida: o jogador pode redirecionar as bombas contra o vilão, causando dano ao atingir o alvo. O script verifica a colisão da bomba com o vilão, aplica o dano correspondente e ativa efeitos visuais e sonoros para intensificar a sensação de impacto, enriquecendo a experiência de jogo.

# COMPLETAR JOGO 1 E 2
```C#
void Start() { }

    // Update is called once per frame
    void Update()
    {
        if (vidaVilao.morreuvilao)
        {
            podeAbrir = true;
            txtAbrir.SetActive(true);
        }

        if (Input.GetKeyDown(KeyCode.F) && abrir && !abriu)
        {
            txtFAbrir.SetActive(false);
            abriu = true;
            completarJogo2.StartCoroutine(completarJogo2.ComeçarCutscene());
        }
    }

    

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("cadeia") && podeAbrir)
        {
            txtAbrir.SetActive(false);
            txtFAbrir.SetActive(true);
            abrir = true;
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("cadeia") && podeAbrir)
        {
            txtFAbrir.SetActive(false);
            abrir = false;
        }
    }
```
No método Start(), não há implementação, pois ele está vazio. Isso indica que a lógica inicial necessária para o script é configurada em outro lugar ou que a função não é usada neste momento.

O método Update() é chamado a cada frame. Ele verifica se a variável morreuvilao do objeto vidaVilao é true, o que indica que o vilão foi derrotado. Se for o caso, a variável podeAbrir é definida como true e o texto txtAbrir é ativado, sinalizando ao jogador que ele pode interagir com a cadeia.

A segunda parte do método Update() verifica se a tecla F foi pressionada, se abrir é true, e se abriu é false. Se todas essas condições forem atendidas, a mensagem txtFAbrir é desativada e abriu é definida como true. Em seguida, é iniciada uma corrotina chamada ComeçarCutscene() a partir do componente completarJogo2, indicando que uma cutscene será exibida para o jogador.

O método OnTriggerEnter(Collider other) é chamado quando o jogador entra em contato com um objeto. Se o objeto colidido tiver a tag "cadeia" e a variável podeAbrir for true, o texto txtAbrir é desativado e txtFAbrir é ativado, instruindo o jogador a pressionar a tecla F para abrir a cadeia. A variável abrir é então definida como true, indicando que a interação é possível.

O método OnTriggerExit(Collider other) é chamado quando o jogador sai de contato com um objeto. Se o objeto tiver a tag "cadeia" e podeAbrir for true, o texto txtFAbrir é desativado e abrir é definido como false, desabilitando a interação.

```C#
public IEnumerator ComeçarCutscene()
    {   somChave.Play();
        porta.SetTrigger("abrir");
        yield return new WaitForSeconds(2f);
        fade.SetTrigger("fechar");
        yield return new WaitForSeconds(2f);
        playableDirector.Play();
        yield return new WaitForSeconds(2f);
        dialogoFinal.StartDialogue();
        yield return new WaitForSeconds((float) playableDirector.duration - 2);
        SceneManager.LoadScene("Creditos");

    }
```
Esse script controla a execução de uma corrotina chamada ComeçarCutscene(), que gerencia a sequência de eventos de uma cutscene no jogo. Primeiramente, ele toca um som com somChave.Play() e ativa uma animação de abertura de porta com porta.SetTrigger("abrir"). Depois, a corrotina espera 2 segundos para permitir que a animação de abertura da porta seja exibida. Em seguida, ativa uma animação de desvanecimento (fade-out) com fade.SetTrigger("fechar") e aguarda mais 2 segundos para garantir que a tela desbote de forma adequada. Após isso, inicia a reprodução de uma cutscene com playableDirector.Play() e espera mais 2 segundos para a transição. A seguir, inicia o diálogo final com dialogoFinal.StartDialogue() e espera até o final da cutscene, menos 2 segundos, usando yield return new WaitForSeconds((float) playableDirector.duration - 2). Por fim, a corrotina carrega a cena "Creditos" com SceneManager.LoadScene("Creditos"), levando o jogador para a tela de créditos após a conclusão da sequência. Essa abordagem permite uma transição suave e envolvente entre os eventos do jogo, aumentando a imersão do jogador.
```C#
```