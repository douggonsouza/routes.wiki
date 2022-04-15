> versão 1.0.0

* _Classe abstrata para de roteamento da requisição_

### CONSTANTES

> _POST
> _GET
> _PUT
> _PATCH
> _DELETE
> _HEAD
> VERBS_HTTP

### MÉTODOS

> regexed(dicionaryInterface): void (static)

* _Recebe dicionario de tradução regex_

> usages(usagesInterface, propertysInterface = null): void (static)

* _Recebe a classe usages_

> benchmarck(benchmarckInteface): void (static)

* _Objeto referência do template_

> block(string, propertysInterface): int|bool (static)

* _Encaminha configuração de roteamento do bloco_

> routing(string, string, string, object = null): bool (static)

* _Encaminha configuração de roteamento_

> redirect(string, propertysInterface = null): int (static)

* _Recarrega a classe de controller_

> location(string): void (static)

* _Recarrega a classe de controller_

> getController(): object (static)

* _Expõe o controller_

> getAutenticate(): object (static)

* _Expõe o autenticate_

> getRegexed(): object (static)

* _Expõe o regexed_

> getBenchmarck(): object (static)

* _Expõe o benchmarck_

> getUsages(): usagesInterface (static)

* _Expṍe o usages_

> getInfos(): propertysInterface (static)

* _Expõe o infos_
