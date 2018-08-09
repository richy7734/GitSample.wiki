`const winston = require('winston');`  
`const myConsoleFormat = winston.format.printf(function (info) {`  
    `return ``${info.level}: ${JSON.stringify(info.message)}``;`  
`});`  
`module.exports = winston.createLogger({`  
    `transports: [`  
        `new winston.transports.Console({ `  
            `format: winston.format.combine(winston.format.colorize(), myConsoleFormat) `  
        `})`  
    `],`  
    `level: 'silly'`   
`});`   
