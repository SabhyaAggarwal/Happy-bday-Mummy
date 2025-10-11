# Happy Birthday Navika! 🎉

A special birthday page with countdown and celebrations!

## Features

- 🎈 **Full-screen colorful balloon border** - Animated balloons floating around the page
- ⏰ **Real-time IST clock** - Displays current Indian Standard Time
- ⏳ **Automatic countdown** - Starts at 11:59:50 PM IST counting down from 10 to 0
- 🔊 **Voice announcements** - Each countdown number is spoken aloud
- 🎵 **Birthday music** - Happy Birthday tune plays at countdown zero
- 🎊 **Birthday message** - "HAPPY BIRTHDAY NAVIKA!" appears with confetti animation

## How to Use

Simply open `index.html` in a web browser. The page will:
1. Display the current time in IST
2. Automatically trigger countdown at 11:59:50 PM
3. Play birthday music and show celebration message

### Testing

For testing purposes, open `test.html` which simulates the countdown without waiting for the actual time:
- Starts with simulated time at 11:59:30 PM
- Time increments every second (not synchronized with real time)
- Countdown automatically triggers at 11:59:50 PM (after 20 seconds)
- Perfect for testing the full countdown experience quickly

## Technical Details

- Pure HTML/CSS/JavaScript (no external dependencies)
- Uses Web Speech API for voice announcements
- Uses Web Audio API to generate birthday tune
- Responsive and works on all modern browsers