# ops-scripts

AWS / OCI の運用スクリプトを1つにまとめたもの。
各ディレクトリは元リポジトリの履歴を保持したまま `git subtree` で取り込んでいる。

| ディレクトリ | 内容 |
|---|---|
| [aws_send_log_to_s3](./aws_send_log_to_s3) | ログを圧縮して S3 へ送る |
| [aws_send_custom_reports](./aws_send_custom_reports) | カスタムメトリクスを CloudWatch へ送る |
| [aws_ec2_template_update](./aws_ec2_template_update) | 起動テンプレートの AMI を自動更新する |
| [aws_unit_testing_support](./aws_unit_testing_support) | AWS 関連スクリプトのユニットテスト補助 |
| [oci_update_lb_ssl](./oci_update_lb_ssl) | OCI ロードバランサの SSL 証明書を自動更新する |

## Author

[Dillen H. Tomida](https://github.com/yuki9431)
