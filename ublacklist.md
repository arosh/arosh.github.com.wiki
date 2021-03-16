## やりたいこと

1. あるフォーマットに従ってパターン、転載先 URL、転載元 URL を Issue に投稿すると、その情報をもとに YAML に追記される
2. YAML をもとに uBlacklist.txt と evidence.md が再生成される
3. プルリクエストが作成される

## アイデア

- master を生成物置き場にする
- develop を YAML 置き場にする
- CI で develop から master を生成する

## シェル芸

```shell
cat domain-list.yml | python3 -c 'import yaml; import json; import sys; print(json.dumps(yaml.safe_load(sys.stdin)));' | jq -r '"*://" + .[].domain + "/*"' > uBlacklist.txt
```

```shell
cat domain-list.yml | python3 -c 'import yaml; import json; import sys; print(json.dumps(yaml.safe_load(sys.stdin)));' | jq -r '.[] | ["`" + .domain + "`", .evidence, .original, .note] | "| " + join(" | ") + " |"' > evidence.md
```