Welcome to the Watch wiki!
I am going to provide you a code which will help you a lot.
<div id="clock">
  <div id="time"></div>
  <div id="date"></div>
</div>

<style>
#clock {
  width: 300px;
  height: 300px;
  border-radius: 50%;
  background: #333;
  color: #ddd;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  font-weight: bold;
}

#time {
  margin-bottom: 20px;
}

#date {
  font-size: 1.5rem;
}
</style>

<script>
function getTime() {
  var date = new Date();
  var hours = date.getHours();
  var minutes = date.getMinutes().toString().padStart(2, '0');
  var seconds = date.getSeconds().toString().padStart(2, '0');
  var ampm = hours >= 12 ? 'PM' : 'AM';
  hours = hours % 12;
  hours = hours ? hours : 12; // the hour '0' should be '12'
  var timeString = `${hours}:${minutes}:${seconds} ${ampm}`;
  document.querySelector('#time').innerHTML = timeString;
  document.querySelector('#date').innerHTML = date.toDateString();
}

setInterval(getTime, 1000);

getTime();
</script>
This code is made by [theprayertimings.com](https://theprayertimings.com/rawalpindi-prayer-times/) which will show you time at your desired location.