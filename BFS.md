Given a 2D board containing 'X' and 'O', capture all regions surrounded by 'X'.

A region is captured by flipping all 'O's into 'X's in that surrounded region.

For example,
X X X X
X O O X
X X O X
X O X X
After running your function, the board should be:

X X X X
X X X X
X X X X
X O X X
```
class Solution {
     public void solve(char[][] board) {
        if(board==null || board.length==0) return;
        int row = board.length;
        int col = board[0].length;
        
        for(int i=0; i<row; i++){
            for(int j=0; j<col; j++){
                if(i==0 || i== row-1 || j==0 || j==col-1){
                    if(board[i][j] == 'O'){
                        dfs(board,i,j);
                    }
                }
            }
        }

        for(int i=0; i<row; i++){
            for(int j=0; j<col; j++){
                if(board[i][j] == 'Y')
                    board[i][j] = 'O';
                else 
                    board[i][j] = 'X';
            }
        }
        
    }

    private void dfs(char[][] board, int i, int j) {
        if (i < 0 || i >= board.length || j < 0 || j >= board[0].length) return;
        if (board[i][j] == 'O') {
            board[i][j] = 'Y';
            dfs(board, i - 1, j);
            dfs(board, i + 1, j);
            dfs(board, i, j - 1);
            dfs(board, i, j + 1);
        }
    }
}
```