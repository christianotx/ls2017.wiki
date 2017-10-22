# visualVM

### Overview
 A aba Overview traz algumas informações interessantes sobre a aplicação, como o número do processo, a classe principal de execução da aplicação, versão da JVM e seus argumentos.

![overview](https://user-images.githubusercontent.com/11683371/31862944-80a57e5e-b725-11e7-99b3-7e177b57a75d.png)

### Monitor
Na aba Monitor temos os gráficos que são atualizados a cada segundo(o tempo pode ser configurado). Ainda a partir desta aba, podemos invocar um “Full Garbage Collection” através do botão “Perform GC” e também podemos fazer um “Heap Dump”, que gravará um snapshot em arquivo “.hprof” contendo várias informações do que havia na heap naquele momento. Útil quando você viu algo estranho e gostaria de manter o histórico daquela ocorrência para ser verificado. No gráfico da  “Heap”, que mostra o que a aplicação está consumindo e o tamanho reservado. Este gráfico em particular pode ser bastante útil quando estamos tentando ajustar os argumentos da JVM relacionados ao uso de memória.

![monitor](https://user-images.githubusercontent.com/11683371/31862950-8b80f0ce-b725-11e7-81ab-ae2910a3d32d.png)

### Threads

Todas as threads podem ser visualizadas na aba “Threads”. Aqui você pode ver os estados das threads, e em “Details” ainda pode conferir o tempo em que determinada thread está executando.

![threads](https://user-images.githubusercontent.com/11683371/31862951-8bac958a-b725-11e7-8ce0-ae6c5358efee.png)

### Profiler
Em Profiler, temos uma poderosa ferramenta onde podemos analisar o desempenho da aplicação em relação à CPU e memória(botões “CPU” e “Memory” respectivamente). No exemplo abaixo, o VisualVM está fazendo o profiling analisando o uso da CPU. Perceba em “Profiling results” – atualizado automaticamente – o tempo que cada método levou para ser executado e a quantidade das invocações.

![profiler - memory](https://user-images.githubusercontent.com/11683371/31863588-29b24704-b72e-11e7-9d66-463f2c9a1630.png)


### Sampler

Em Sampler também podemos analisar o desempenho da aplicação em relação ao uso da CPU e memória. No sampler funciona pegando vários thread dumps e analisando stack traces da execução. É mais rápido, porém menos preciso, uma vez que não exige alterações em runtime no seu bytecode (o que poderia ser um risco para a aplicação).

### CPU
![cpu sampler](https://user-images.githubusercontent.com/11683371/31862948-8b18b6b2-b725-11e7-844f-1f0c2df10bfd.png)

### Memory 
![memory sampler](https://user-images.githubusercontent.com/11683371/31862949-8b4a713e-b725-11e7-9226-ebe8148c7270.png)

### Visual GC

Utilizando o Tools => Plugins do visualVM instalei a ferramenta Visual GC que mostra o consumos das etapas na estrutura da heap e também gráficos em tempo real.

![visual gc](https://user-images.githubusercontent.com/11683371/31863236-c86d92cc-b729-11e7-8a9f-8ec14f381527.png)



