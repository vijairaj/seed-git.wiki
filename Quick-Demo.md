Quick demo of using the built executables
-----------------------------------------

[![asciicast](https://asciinema.org/a/24770.png)](https://asciinema.org/a/24770)

### Initialize the git database
    ./init-db

### Add a file to the cache tree / track a file
    echo "Sample text" > sample.txt
    ./update-cache sample.txt

### Check status of tracked files
    ./show-diff
    echo "New text" >> sample.txt
    ./show-diff

### Write the cache tree to the db
    sha=$(./write-tree)

### Associate the tree with a commit
    echo "Initial commit" | ./commit-tree $sha

### Read a tree from the db
    ./read-tree $sha