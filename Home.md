
ローカルからファイルをアップロードするあのわずらわしさを無くしたくて、、
テストでちょいっと使いたい時とか本当、面倒くさいので、自動化したいと思い試しました。


##準備

npmを使用して必要なモジュールをインストールします。

「grunt-cli」をグローバルインストール(まだインストールしていなければ)

```ruby:
npm install -g grunt-cli 
```

作業ディレクトリに移動して

```ruby:
mkdir test_upload
```

package.jsonを作成

```ruby:
npm init 

```

「grunt」と「grunt-ssh」と「grunt-contrib-watch」のモジュールをインストール

```ruby:

npm install grunt grunt-ssh grunt-contrib-watch --save-dev

```

##Gruntfile

package.jsonと同じディレクトリにGruntfile.jsを作成・編集

```ruby:
module.exports = function(grunt) {
  grunt.initConfig({
    watch: {
      coffee:{
        tasks: 'sftp',
        files:['src/index.html']
      }
    },
    sftp: {
      test: {
        files: {
          "src/": "src/index.html"
        },
        options: {
          path: '<デプロイ先>',
          host: '<ホスト名>',
          username: '<ユーザー名>',
          password: '<パスワード>',
          privateKey: grunt.file.read("<pemのパス>"),
          srcBasePath: 'src/'
        }
      }
    }
  });
  grunt.loadNpmTasks('grunt-contrib-watch');
  grunt.loadNpmTasks('grunt-ssh');
  grunt.registerTask('default', [ 'sftp' ]);
};

```

##Gruntコマンドで実行してみる

```ruby:

grunt watch

```

「index.html」を監視して、更新されれば勝手にサーバーにアップロードされます。


##おわり


※ここでは説明はしませんが、事前にEC2でsshログインできる状態にしておく

ローカル開発環境など、EC2以外でもテストで使っていきたい。
