<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.0/jquery.min.js">
</script>
<script>
console.log("abc")
var url = "https://img.shields.io/maven-central/v/com.spotify/scio-core_2.11.json";
console.log("hello");
$.getJSON(url, function(data) {
  var v = data.value.substr(1);
  console.log(v);
  document.write(v);
})
</script>