Welcome to the td wiki!
var express = require('express');
var app = express();

var channels = {
};

app.get('/', function(req, res) {
        res.json(channels);
});

app.get('/getch/:id', function(req, res) {
        res.json(channels[req.params.id]);
});

app.get('/mkch', function(req, res) {
        const id = req.query.id;
        const pw = req.query.pw;
        channels[id] = { "pw": pw, "todos": [] };
        res.send("channel list : " + JSON.stringify(channels) );
});

app.get('/pubch', function(req, res) {
        const id = req.query.id;
        const pw = req.query.pw;
        const td = req.query.td;

        // 비번 체크 생략

        channels[id]["todos"].push({todo: td, time: Date.now()});

        res.send("Publish item to ch" + JSON.stringify(channels[id]));
});

app.listen(48484, function() {
        console.log("API app listening on port 48484");
});
