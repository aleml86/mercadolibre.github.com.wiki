<! Doctype html>
<! - [If lt IE 7]> <html class = "no-js-lt lt IE9-IE7 IE6 lt-IE8" lang = "PT"> <[endif] ->
<! - [If IE 7]> <html class = "no-js lt-IE9 ie7 lt-IE8" lang = "PT"> <[endif] ->
<! - [If IE 8]> <html class = "no-js IE8 lt-IE9" lang = "PT"> <[endif] ->
<! - [If (gt IE 8) |! (IE)]> <! -> < html  class = " no-js "  lang = " PT " > ! <! - <[endif] ->
< cabeça >
	{% Incluem meta-tags.html%}
	< title > {{Page.Title}} </ title >
	{% Incluem link-tags.html%}
	{% Incluem scripts-tags-head.html%}
</ cabeça >

    {% Incluem header.html%}

	< seção  class = " principal ch-g1 " >
		< seção  class = " description ch-g1 " >
			< artigo >
				< h2 > A nossa API. Suas idéias. </ h2 >
				< h3 >
					Comece a construir apps incríveis. < br >
					Temos 70 milhões de usuários de espera apenas para você.
				</ h3 >
				< a  href = " / primeiro-passo "  class = " ch-btn btn-big-ch " > dar seus primeiros passos </ a >
          			< a  class = " description-secundário-action "  href = " / desenvolver-conosco " > Por que Desenvolver With Us </ a >

				< figure > < img  src = " images / puzzle.png "  alt = " quebra-cabeça logotipo "  width = " 351 "  altura = " 239 " /> </ figura >
			</ Artigo >
		</ seção >

		< seção  class = " do-it ch-g1 casa-content " >
			< artigo  class = " ch-G1-4 " >
				< h3 > < a  href = " / application-manager " > Criar seu aplicativo </ a > </ h3 >
				< div  class = " criar " > </ div >
				< p > Crie seu próprio aplicativo e começar a jogar com a nossa API. </ p >
				< p > < a  href = " / application-manager "  class = " SeeTodas " > Vá agora </ a > </ p >
			</ Artigo >

			< artigo  class = " ch-G1-4 " >
				< h3 > < a  href = " / autenticação de e-autorização " > Autenticação </ a > </ h3 >
				< div  class = " aprender " > </ div >
				< p > Você criar aplicativos que fornecem serviços aos usuários, então você precisa de uma ferramenta para controlar o acesso! Nós fornecemos que usando OAuth 2.0. </ p >
				< p > < a  href = " / autenticação de e-autorização "  class = " SeeTodas " > Saiba mais </ a > </ p >
			</ Artigo >
	
			< artigo  class = " ch-G1-4 " >
			
				< h3 > < a  href = " / versão / " > O controle de versão API </ a > </ h3 >
				< div  class = " criar " > </ div >
				< p > Developers Program do MercadoLibre recomenda o uso de V1 API, a nossa marca versão nova e mais estável API. </ p >
				< p > < a  href = " / versão / "  class = " SeeTodas " > Saiba mais </ a > </ p >
			</ Artigo >

	< artigo  class = " ch-G1-4 " >
			
				< h3 > < a  href = " / dev-conf / " > conferência MercadoLibre Desenvolvimento </ a > </ h3 >
				< div  class = " colaborar " > </ div >
				< p > Primeira conferência de desenvolvimento, São Paulo, Brasil. </ p >
				< p > < a  href = " / dev-conf / "  class = " SeeTodas " > Saiba mais </ a > </ p >
			</ Artigo >

		</ seção >
	</ seção >

	{% Incluem footer.html%}
</ corpo >
</ html >