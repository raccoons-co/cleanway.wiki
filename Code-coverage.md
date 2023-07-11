### Istanbul with ts-node.

~~~json
"scripts": {
  "test": "nyc ts-node src/test/EntryPoint"
}
~~~
or register *ts-node* without using CLI
~~~json
"scripts": {
  "test": "nyc node -r ts-node/register src/test/EntryPoint"
}
~~~
