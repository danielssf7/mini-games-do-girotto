# mini-games-do-girotto
Projeto-Do-Jogo-Girotto-Arthur-Picanco-e-Daniel-Orlando Esse é o projeto de um jogo que possui três minijogos, cujo mesmo programado em C, feito por Arthur Picanço e Daniel Orlando:  #include &lt;stdio.h> #include &lt;stdlib.h> #include &lt;time.h>  int main() { srand(time(NULL));

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() 
{
	srand(time(NULL));

	int opcao;

	while(1) 
	{
		system("cls || clear");
		printf("\n-----Menu Principal-----\n");
		printf("1: Perguntas e Respostas\n");
		printf("2: Cobra na Caixa!\n");
		printf("3: Gousmar War\n");
		printf("4: Sair\n\n");

		printf("Selecione o jogo que voce deseja: ");
		scanf("%d", &opcao);

		switch(opcao) 
		{

			case 1: 
			{
				system("cls || clear");
				char jogarnovamente;
				do
				{
				char resposta;

				printf("\n-------------------------------");
				printf("\n-----Perguntas e Respostas-----\n\n");
				printf("* Nesse jogo havera 5 perguntas e voce tera que responde-las:\n\n");
				printf("-> Pergunta 1: Qual dessas nao eh uma formula-bem-formada(FBF)?\n");
				printf("a) ~P ^ Q -> (Q v R)\n");
				printf("b) P ^ <-> (P ^ ~Q)\n");
				printf("c) ~Q v (P -> Q) <-> ~R\n");
				printf("d) R ^ Q v(~Q v R) -> (P <-> Q)\n\n");

				printf("Digite a letra com a resposta: ");
				scanf(" %c", &resposta);

				if(resposta == 'b') 
				{
					printf("\nCorreto!\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				} 
				else if(resposta == 'a' || resposta == 'c' || resposta == 'd') 
				{
					printf("\nIncorreto!\n");
					printf("\nResposta certa letra: b)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				else
				{	
					printf("\nInvalido!\n");
					printf("\nResposta certa letra: b)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				printf("-> Pergunta 2: Traduza para a linguagem corrente a frase: 'Se Jose eh elegante e cheiroso, entao ele eh bonito'.\n");
				printf("Considerando: E = elegante, C = Cheiroso, B = Bonito.\n");
				printf("a) (E ^ C) <-> B\n");
				printf("b) (E v C) -> B\n");
				printf("c) E ^ C -> B\n");
				printf("d) (E ^ C) -> B\n\n");

				printf("Digite a letra com a resposta: ");
				scanf(" %c", &resposta);

				if(resposta == 'd') 
				{
					printf("\nCorreto!\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				} 
				else if(resposta == 'a' || resposta == 'b' || resposta == 'c') 
				{
					printf("\nIncorreto!\n");
					printf("\nResposta certa letra: d)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				else
				{
					printf("\nInvalido!\n");
					printf("\nResposta certa letra: d)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				printf("-> Pergunta 3: Traduza para a linguagem simbolica a frase: 'Nao eh verdade que Gustavo nao eh dj ou cantor, mas eh musico'.\n");
				printf("Considerando: D = Dj, C = Cantor, M = Musico.\n");
				printf("a) ~D ^ C v M\n");
				printf("b) ~(~D v C) ^ M\n");
				printf("c) ~(D v C) ^ M\n");
				printf("d) ~(~D v C) v M\n\n");

				printf("Digite a letra com a resposta: ");
				scanf(" %c", &resposta);

				if(resposta == 'b') 
				{
					printf("\nCorreto!\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				} 
				else if(resposta == 'a' || resposta == 'c' || resposta == 'd') 
				{
					printf("\nIncorreto!\n");
					printf("\nResposta certa letra: b)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				else
				{
					printf("\nInvalido!\n");
					printf("\nResposta certa letra: b)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				printf("-> Pergunta 4: Traduza para a linguagem simbolica a frase: 'Se Thiago fala japones ou nao fala chines, entao ele fala portugues'.\n");
				printf("Considerando: J = Japones, C = Chines, P = Portugues.\n");
				printf("a) (J ^ C) -> P\n");
				printf("b) J ^ ~C -> P\n");
				printf("c) (J v ~C) -> P \n");
				printf("d) J v ~P -> C\n\n");

				printf("Digite a letra com a resposta: ");
				scanf(" %c", &resposta);

				if(resposta == 'c') 
				{
					printf("\nCorreto!\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				} 
				else if(resposta == 'a' || resposta == 'b' || resposta == 'd') 
				{
					printf("\nIncorreto!\n");
					printf("\nResposta certa letra: c)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				else
				{
					printf("\nInvalido!\n");
					printf("\nResposta certa letra: c)\n");
					printf("\nAperte ENTER para a proxima pergunta!\n");
					getchar();
					getchar();
				}
				printf("-> Pergunta 5: Traduza para a linguagem corrente a proposicao: '~(F v B) ^ (T v ~H) \n");
				printf("Considerando: F = Futebol, B = Basquete, T = Tenis, H = Handebol.\n");
				printf("a) Nao eh verdade que Jorge joga futebol ou basquete, mas joga tenis ou nao joga handebol.\n");
				printf("b) Nao eh verdade que Jorge joga futebol ou basquete e joga tenis, ou ele não joga handebol.\n");
				printf("c) Nao eh verdade que Jorge joga futebol ou nao joga basquete, mas joga tenis ou handebol.\n");
				printf("d) Nao eh verdade que Jorge joga futebol ou basquete, ou ele joga tenis e nao joga handebol.\n\n");

				printf("Digite a letra com a resposta: ");
				scanf(" %c", &resposta);

				if(resposta == 'a') 
				{
					printf("\nCorreto!\n\n");
				} 
				else if(resposta == 'b' || resposta == 'c' || resposta == 'd') 
				{
					printf("\nIncorreto!\n");
					printf("\nResposta certa letra: a)\n\n");
				}
				else
				{
					printf("\nInvalido!\n");
					printf("\nResposta certa letra: a)\n\n");
				}
					printf("Voce concluiu o Perguntas e Respostas!\n\n");
					printf("Deseja jogar novamente? (s/n): ");
					scanf(" %c", &jogarnovamente);
					getchar(); 
                } 
				while(jogarnovamente == 's' || jogarnovamente == 'S');
				
				break;
			}
			case 2:	
			{
    			system("cls || clear");
    			char jogarnovamente;
    			do
    			{
  				int caixa, cobra, botao;
        		int jogadoratual;
        		int jogador1, jogador2;
        		int abertas[5] = {0,0,0,0,0}; // controle de caixas abertas

        		printf("\n--------------------------");
 	  	        printf("\n----- Cobra na Caixa -----\n\n");
 	  	        printf("* Nesse jogo havera 5 caixas e voce vai ter que achar a certa!, se nao voce perde!\n\n");
                
        		printf("Esses sao os personagens:\n");
        		printf("1 - Ignis\n");
        		printf("2 - Valerius\n");
        		printf("3 - Kaelith\n");
        		printf("4 - Draken\n");
        		printf("5 - Zephyra\n");
        		printf("6 - Thalric\n");
        		printf("7 - Nyx\n");
        		printf("\nEscolha um nome para o Jogador 1: ");

        		scanf("%d",&jogador1);

        		if(jogador1 == 1) printf("\nJogador 1 escolheu: Ignis\n");
        		if(jogador1 == 2) printf("\nJogador 1 escolheu: Valerius\n");
        		if(jogador1 == 3) printf("\nJogador 1 escolheu: Kaelith\n");
        		if(jogador1 == 4) printf("\nJogador 1 escolheu: Draken\n");
        		if(jogador1 == 5) printf("\nJogador 1 escolheu: Zephyra\n");
        		if(jogador1 == 6) printf("\nJogador 1 escolheu: Thalric\n");
        		if(jogador1 == 7) printf("\nJogador 1 escolheu: Nyx\n");

        		printf("\nEsses sao os personagens:\n");
        		printf("1 - Ignis\n");
        		printf("2 - Valerius\n");
        		printf("3 - Kaelith\n");
        		printf("4 - Draken\n");
        		printf("5 - Zephyra\n");
        		printf("6 - Thalric\n");
        		printf("7 - Nyx\n");
        		printf("\nEscolha um nome para o Jogador 2: ");

        		scanf("%d",&jogador2);
        
        		while(jogador2 == jogador1)
        		{
            		printf("\nNome ja escolhido! Escolha outro: ");
            		scanf("%d",&jogador2);
        		}

        		if(jogador2 == 1) printf("\nJogador 2 escolheu: Ignis");
        		if(jogador2 == 2) printf("\nJogador 2 escolheu: Valerius");
        		if(jogador2 == 3) printf("\nJogador 2 escolheu: Kaelith");
        		if(jogador2 == 4) printf("\nJogador 2 escolheu: Draken");
        		if(jogador2 == 5) printf("\nJogador 2 escolheu: Zephyra");
        		if(jogador2 == 6) printf("\nJogador 2 escolheu: Thalric");
        		if(jogador2 == 7) printf("\nJogador 2 escolheu: Nyx");

        		jogadoratual = rand() % 2;

        		printf("\n\n===HISTORIA DO JOGO=== ");
        		printf("\n\nDois exploradores estao presos na Camara do Equilibrio, uma tumba egipcia lendaria.\n");
        		printf("Pressione ENTER pra continuar\n");
        		getchar();
        		getchar();
        		printf("\nNo centro da sala, cinco caixas de pedra flutuam e se movem magicamente.\n");
        		printf("Pressione ENTER pra continuar\n");
        		getchar();
        		printf("=======DESAFIO=======");
        		printf("\nUma caixa contem o Escaravelho de Ouro (o botao para abrir a porta);");
        		printf("\nOutra caixa esconde a Sombra de Apofis (uma serpente mortal);");
        		printf("\nAs outras tres estao vazias.");
        		printf("\n\nPressione ENTER pra continuar");
        		getchar();
               
        		if(jogadoratual == 0)
            		printf("\n\nJogador 1 comeca!\n");
        		else
            		printf("\n\nJogador 2 comeca!\n");

        		cobra = rand()%5 + 1;
        		botao = rand()%5 + 1;

        		while(botao == cobra) 
        		{
            		botao = rand()%5 + 1;
        		}

        		while(1) 
        		{
            		if(jogadoratual == 0)
                		printf("\nJogador 1 escolha uma caixa (1-5): ");
            		else
                		printf("\nJogador 2 escolha uma caixa (1-5): ");

            		scanf("%d",&caixa);
            		
            		if(caixa < 1 || caixa > 5)
            		{
                		printf("Escolha invalida! Tente novamente.\n");
                		continue;
            		}

            		if(abertas[caixa-1] == 1)
            		{
                		printf("\nEssa caixa ja foi aberta! \nEscolha outra.\n");
                		continue;
					}

            		abertas[caixa-1] = 1;

            		if(caixa == cobra) 
            		{
                		printf("\nSombra de Apofis! (cobra)\nVoce perdeu!\n");
                		if(jogadoratual == 0)
                    		printf("\nJogador 2 venceu!\n");
                		else
                    		printf("\nJogador 1 venceu!\n");
                		break;
					}

            		if(caixa == botao) 
            		{
                		printf("\nVoce encontrou o Escaravelho de Ouro! (botao)\n");
                		if(jogadoratual == 0)
                    		printf("\nJogador 1 venceu!\n");
                		else
                    		printf("\nJogador 2 venceu!\n");
                		break;
					}

            		printf("\nCaixa vazia!\n");

            
            		if(jogadoratual == 0)
                		jogadoratual = 1;
            		else
                		jogadoratual = 0;
        		}

        		printf("Voce concluiu o Cobra na Caixa!\n\n");
        		printf("Deseja jogar novamente? (s/n): ");
        		scanf(" %c", &jogarnovamente);
        		getchar(); 

    			} 
    				while(jogarnovamente == 's' || jogarnovamente == 'S');
               
    				break;
			} 	
			case 3: 
			{
				system("cls || clear");
				char jogarnovamente;
				do
				{
				int g1[2] = {5,5};
    			int g2[2] = {1,1};

    			int escolha, exercito, alvo, quant;
				int jogada_concluida = 0;  

    			printf("\n-----------------------");
    			printf("\n----- Gousmas War -----\n\n");
    			printf("* Nesse jogo cada jogador controla suas gousmas, sendo que elas terao seus niveis de furia.");
    			printf("\nCada jogador deve atacar a gousma inimiga ou dividir sua propria, vence quem destruir as duas gousmas inimigas.\n");

    			while(1)
	{
        		if(g1[0] == -1 && g1[1] == -1) 
				{
            		printf("\nJogador 2 venceu!\n");
            		break;
                }

        		if(g2[0] == -1 && g2[1] == -1)
				{
            		printf("\nJogador 1 venceu!\n");
           	    	break;
                }
                do{
			
        		printf("\n--- TURNO JOGADOR 1 ---\n\n");
        		
				if(g1[0] == -1)
				{
 					printf("Gousma 1: Destruida!\n");
				}
				else
				{
					printf("Gousma 1: %d\n", g1[0]);
				}
				if(g1[1] == -1)
				{
    				printf("Gousma 2: Destruida!\n");
				}
	   		 	else
				{
					printf("Gousma 2: %d\n", g1[1]);
				}
				
        		printf("\n1 - Atacar\n");
        		printf("2 - Dividir\n\n");
        		scanf("%d", &escolha);
            
        		if(escolha == 1)
        {
            	printf("\nEscolha sua gousma (1 ou 2): ");
            	scanf("%d", &exercito);
            	exercito--;
				
				if(exercito < 0 || exercito > 1)
				{
					printf("\nOpcao invalida!\n");
					continue;	
				}
				
            	if(g1[exercito] == -1)
				{
                	printf("\nEsta gousma ja foi destruida!\n");
                	continue;
                }
            	else
			{
                	printf("Escolha alvo (1 ou 2): ");
                	scanf("%d", &alvo);
                	alvo--;
                
                if(alvo < 0 || alvo > 1)
				{
    				printf("\nAlvo invalido!\n");
    				continue;
				}
                
                if(g2[alvo] == -1)
				{
                    printf("\nAlvo destruido!\n");
                }
                else
				{
                    g2[alvo] += g1[exercito];

                    printf("\nAtaque realizado!\n");
                    printf("\nFuria inimiga agora: %d\n", g2[alvo]);

                    if(g2[alvo] > 5)
					{
                        printf("\nA Gousma inimiga se desintegrou!\n");
                        g2[alvo] = -1;
                    }
                }
            }
        }
        		else if(escolha == 2)
        {
            	printf("\nQual gousma dividir (1 ou 2): ");
            	scanf("%d",&exercito);
            	exercito--;

				if(exercito < 0 || exercito > 1)
				{
					printf("\nOpcao invalida!\n");
					continue;	
				}
				
            	if(g1[exercito] <= 1)
				{
                	printf("\nFuria insuficiente para dividir!\n");
            	}
            	else
			{
                int nova = (exercito == 0) ? 1 : 0;

                if(g1[nova] != -1)
				{
					printf("\nJa possui duas gousmas!\n");
                }
                else
				{
                    printf("\nQuantas furias transferir: ");
                    scanf("%d", &quant);

                    if(quant > 0 && quant < g1[exercito])
					{
                        g1[exercito] -= quant;
                        g1[nova] = quant;

                        printf("\nDivisao realizada!\n");
                    }
                }
            }
        }
        		else
				{
					printf("\nOpcao Invalida!\n");
					continue;
				}
}	while( (escolha == 1 || escolha == 2)&& g1[0] == -1 || g1[1]==-1);

do{

        		printf("\n--- TURNO JOGADOR 2 ---\n\n");
        	
				if(g2[0] == -1)
				{
    				printf("Gousma 1: Destruida!\n");
 	  	        }	
				else
				{
					printf("Gousma 1: %d\n", g2[0]);
				}
				if(g2[1] == -1)
				{
					printf("Gousma 2: Destruida!\n");
				}
				else
				{
				printf("Gousma 2: %d\n", g2[1]);
				}

        		printf("\n1 - Atacar\n");
        		printf("2 - Dividir\n\n");
        		scanf("%d", &escolha);

        		if(escolha == 1)
        {
            	printf("\nEscolha sua gousma (1 ou 2): ");
            	scanf("%d", &exercito);
            	exercito--;
            	
            	if(exercito < 0 || exercito > 1)
				{
					printf("\nOpcao invalida!\n");
					continue;	
				}
            	
            	if(g2[exercito] == -1)
				{
                	printf("\nEsta gousma ja foi destruida!\n");
                	continue;
            	}
            	else
			{
                printf("Escolha alvo (1 ou 2): ");
                scanf("%d", &alvo);
                alvo--;
                
                if(alvo < 0 || alvo > 1)
				{
    				printf("\nAlvo invalido!\n");
    				continue;
				}

                if(g1[alvo] == -1)
				{
                    printf("\nAlvo destruido!\n");
                }
                else
				{
                    g1[alvo] += g2[exercito];

                    printf("\nAtaque realizado!\n");
                    printf("\nFuria inimiga agora: %d\n", g1[alvo]);

                    if(g1[alvo] > 5)
					{
                        printf("\nA Gousma inimiga se desintegrou!\n");
                        g1[alvo] = -1;
                    }
                }
            }
        }
        		else if(escolha == 2)
        {
            	printf("\nQual gousma dividir (1 ou 2): ");
            	scanf("%d", &exercito);
            	exercito--;
            	
            	if(exercito < 0 || exercito > 1)
				{
					printf("\nOpcao invalida!\n");
					continue;	
				}

            	if(g2[exercito] <= 1)
				{
                	printf("\nFuria insuficiente!\n");
            	}
            	else
			{
                int nova = (exercito == 0) ? 1 : 0;

                if(g2[nova] != -1)
				{
                    printf("\nJa possui duas gousmas!\n");
                }
                else 
				{
                    printf("\nQuantas furias transferir: ");
                    scanf("%d", &quant);

                    if(quant > 0 && quant < g2[exercito])
					{
					g2[exercito] -= quant;
      				g2[nova] = quant;

					printf("Divisao realizada!\n");
                    }
                }
            }
        }
				else
				{
					printf("\nOpcao Invalida!\n");
					
				}
				
    }while( (escolha == 1 || escolha == 2)&& g2[0] == -1 || g2[1]==-1);
}
    
					printf("\nVoce concluiu o Gousmar War!\n\n");
    				printf("Deseja jogar novamente? (s/n): ");
					scanf(" %c", &jogarnovamente);
					getchar(); 
			    } 
	   	   	   	    while(jogarnovamente == 's' || jogarnovamente == 'S');
			   
    				break;
		    }
		
             case 4:
    		{
 	            printf("\n-------------------------------");
                printf("\nSaindo...");
                exit(0);
	            break;
            }		
                default: 
            { 
				printf("\nOpcao Invalida!\n\n");
			    printf("Escolha entre 1, 2, 3 ou 4\n\n");
			    getchar();
			    getchar();
            }
        }
    }
    			return (0);
}
