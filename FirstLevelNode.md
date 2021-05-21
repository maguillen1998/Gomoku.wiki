# Members
1. connections: this is a list of nodes with which the this instance is conceptually connected to
1. AIData: 
1. enemyData: 
1. row: denotes the row of the space on the board which the node represents
1. column: denotes the column of the space on the board which the node represents
# Methods
`def __init__(self, data=1, row=0, column=0):`
        `self.connections = []`
        `self.AIData = data`
        `self.enemyData = 1`
        `self.row = row`
        `self.column = column`