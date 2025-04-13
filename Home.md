Welcome to the satsigner wiki!

## Fetching prices multiple times on the `accountList` Page
<img width="444" alt="Screenshot 2025-04-07 at 12 23 58" src="https://github.com/user-attachments/assets/144f289f-565d-4b69-a1d3-8ddd3e30ddbf" />
![Screenshot 2025-04-07 at 12 53 42](https://github.com/user-attachments/assets/02441aa8-7f26-4b46-98b1-b8ee6bb6fa90)

When there is a loaded wallet fetch price calls are made multiple times (>30) even on the index page 
<img width="391" alt="Screenshot 2025-04-07 at 12 56 42" src="https://github.com/user-attachments/assets/3ac8d82e-51a3-4e3e-8d17-19e29d057c85" />

Multiple calls are made to these endpoints
- `curl https://mempool.space/api/v1/historical-price?currency=USD&timestamp=1742056198`
- `curl https://mempool.space/api/v1/prices`

### Other Recommendations
[Enable quick actions](https://github.com/evanbacon/expo-quick-actions/)
[Enable push notifications](https://www.npmjs.com/package/expo-notifications)
- Clean up Keyboard events
- Utilize Xcode's Memory Graph Debugger or Android Profiler