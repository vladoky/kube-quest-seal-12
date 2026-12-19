# КУБ-КВЕСТ · Печать 12 — Метки

ПЕЧАТЬ 12 — МЕТКИ

Примени labels.yaml. В кластере появятся звери.
Страницу хранит тот, кто одновременно:
  kind=beast  И  temper=calm

Не перебирай их по одному — спроси селектором:

    kubectl get pods -l kind=beast,temper=calm

Узнав имя, прочитай страницу из его аннотации:

    kubectl get pod <имя> -o jsonpath='{.metadata.annotations.page}'

KUBE

---
Следующий репозиторий откроет преподаватель.
