```
git commit -m "Fix IOResult usage in VirtualIOCard to resolve compilation error

- Updated VirtualIOCard.cs to use new IOResult<bool> { ErrorCode, Value } instead of nonexistent IOResult<bool>.Success.
- Ensured compatibility with IOTable.csv format (Key,CardIndex,DI/DO,Port,Bit,DeviceType).
- Verified sensor simulation and automation workflow functionality with Upper_In_Sensor and Upper_Out_Sensor.
- No changes to IOManager.cs, Assem_Form.cs, or StateMachine.cs as they are compatible with new IOResult usage.
```