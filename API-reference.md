<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [AbstractValueSource\`1](#T-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1 'Lidsvaldr.WorkflowComponents.Abstracts.AbstractValueSource`1')
  - [Exhaustible](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Exhaustible 'Lidsvaldr.WorkflowComponents.Abstracts.AbstractValueSource`1.Exhaustible')
  - [IsExhausted](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-IsExhausted 'Lidsvaldr.WorkflowComponents.Abstracts.AbstractValueSource`1.IsExhausted')
  - [IsValueReady](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-IsValueReady 'Lidsvaldr.WorkflowComponents.Abstracts.AbstractValueSource`1.IsValueReady')
  - [Lidsvaldr#WorkflowComponents#IValueSource#ValueType](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Lidsvaldr#WorkflowComponents#IValueSource#ValueType 'Lidsvaldr.WorkflowComponents.Abstracts.AbstractValueSource`1.Lidsvaldr#WorkflowComponents#IValueSource#ValueType')
  - [Pull(value)](#M-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Pull-`0@- 'Lidsvaldr.WorkflowComponents.Abstracts.AbstractValueSource`1.Pull(`0@)')
- [ComponentsResources](#T-Lidsvaldr-WorkflowComponents-ComponentsResources 'Lidsvaldr.WorkflowComponents.ComponentsResources')
  - [Culture](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-Culture 'Lidsvaldr.WorkflowComponents.ComponentsResources.Culture')
  - [ExecutionException](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-ExecutionException 'Lidsvaldr.WorkflowComponents.ComponentsResources.ExecutionException')
  - [InputTypeMismatch](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-InputTypeMismatch 'Lidsvaldr.WorkflowComponents.ComponentsResources.InputTypeMismatch')
  - [InvalidInputDelegate](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-InvalidInputDelegate 'Lidsvaldr.WorkflowComponents.ComponentsResources.InvalidInputDelegate')
  - [ResourceManager](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-ResourceManager 'Lidsvaldr.WorkflowComponents.ComponentsResources.ResourceManager')
  - [ThreadLimitMustBePositive](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-ThreadLimitMustBePositive 'Lidsvaldr.WorkflowComponents.ComponentsResources.ThreadLimitMustBePositive')
- [ConstSource\`1](#T-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1')
  - [#ctor(value,exhaustible)](#M-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-#ctor-`0,System-Boolean- 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1.#ctor(`0,System.Boolean)')
  - [_exhausted](#F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_exhausted 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1._exhausted')
  - [_exhaustible](#F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_exhaustible 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1._exhaustible')
  - [_value](#F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_value 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1._value')
  - [Exhaustible](#P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-Exhaustible 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1.Exhaustible')
  - [IsExhausted](#P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-IsExhausted 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1.IsExhausted')
  - [IsValueReady](#P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-IsValueReady 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1.IsValueReady')
  - [Pull(value)](#M-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-Pull-`0@- 'Lidsvaldr.WorkflowComponents.Arguments.ConstSource`1.Pull(`0@)')
- [EnumerableSource\`1](#T-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1')
  - [#ctor(enumerable,exhaustible)](#M-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-#ctor-System-Collections-Generic-IEnumerable{`0},System-Boolean- 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1.#ctor(System.Collections.Generic.IEnumerable{`0},System.Boolean)')
  - [_enumerator](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_enumerator 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1._enumerator')
  - [_exhausted](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_exhausted 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1._exhausted')
  - [_exhaustible](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_exhaustible 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1._exhaustible')
  - [_hasNext](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_hasNext 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1._hasNext')
  - [Exhaustible](#P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-Exhaustible 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1.Exhaustible')
  - [IsExhausted](#P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-IsExhausted 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1.IsExhausted')
  - [IsValueReady](#P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-IsValueReady 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1.IsValueReady')
  - [Pull(value)](#M-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-Pull-`0@- 'Lidsvaldr.WorkflowComponents.Arguments.EnumerableSource`1.Pull(`0@)')
- [ExecutionException](#T-Lidsvaldr-WorkflowComponents-Utility-ExecutionException 'Lidsvaldr.WorkflowComponents.Utility.ExecutionException')
  - [#ctor(source,args,inner)](#M-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-#ctor-System-String,System-Object[],System-Exception- 'Lidsvaldr.WorkflowComponents.Utility.ExecutionException.#ctor(System.String,System.Object[],System.Exception)')
  - [_args](#F-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-_args 'Lidsvaldr.WorkflowComponents.Utility.ExecutionException._args')
  - [_sourceName](#F-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-_sourceName 'Lidsvaldr.WorkflowComponents.Utility.ExecutionException._sourceName')
  - [ExecutionArguments](#P-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-ExecutionArguments 'Lidsvaldr.WorkflowComponents.Utility.ExecutionException.ExecutionArguments')
  - [SourceName](#P-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-SourceName 'Lidsvaldr.WorkflowComponents.Utility.ExecutionException.SourceName')
- [IValueSource](#T-Lidsvaldr-WorkflowComponents-IValueSource 'Lidsvaldr.WorkflowComponents.IValueSource')
  - [IsExhausted](#P-Lidsvaldr-WorkflowComponents-IValueSource-IsExhausted 'Lidsvaldr.WorkflowComponents.IValueSource.IsExhausted')
  - [IsValueReady](#P-Lidsvaldr-WorkflowComponents-IValueSource-IsValueReady 'Lidsvaldr.WorkflowComponents.IValueSource.IsValueReady')
  - [ValueType](#P-Lidsvaldr-WorkflowComponents-IValueSource-ValueType 'Lidsvaldr.WorkflowComponents.IValueSource.ValueType')
  - [Pull(value)](#M-Lidsvaldr-WorkflowComponents-IValueSource-Pull-System-Object@- 'Lidsvaldr.WorkflowComponents.IValueSource.Pull(System.Object@)')
- [NodeArgumentArray\`1](#T-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1 'Lidsvaldr.WorkflowComponents.Utility.NodeArgumentArray`1')
  - [#ctor(array)](#M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-#ctor-`0[]- 'Lidsvaldr.WorkflowComponents.Utility.NodeArgumentArray`1.#ctor(`0[])')
  - [_array](#F-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-_array 'Lidsvaldr.WorkflowComponents.Utility.NodeArgumentArray`1._array')
  - [Item](#P-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-Item-System-Int32- 'Lidsvaldr.WorkflowComponents.Utility.NodeArgumentArray`1.Item(System.Int32)')
  - [Length](#P-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-Length 'Lidsvaldr.WorkflowComponents.Utility.NodeArgumentArray`1.Length')
  - [GetEnumerator()](#M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-GetEnumerator 'Lidsvaldr.WorkflowComponents.Utility.NodeArgumentArray`1.GetEnumerator')
  - [System#Collections#IEnumerable#GetEnumerator()](#M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-System#Collections#IEnumerable#GetEnumerator 'Lidsvaldr.WorkflowComponents.Utility.NodeArgumentArray`1.System#Collections#IEnumerable#GetEnumerator')
- [NodeExecuter](#T-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter')
  - [#ctor(d,threadLimit,name)](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-#ctor-System-Delegate,System-Int32,System-String- 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.#ctor(System.Delegate,System.Int32,System.String)')
  - [_activeTasks](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_activeTasks 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter._activeTasks')
  - [_inputs](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_inputs 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter._inputs')
  - [_lockGuard](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_lockGuard 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter._lockGuard')
  - [_outputs](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_outputs 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter._outputs')
  - [_threadLimit](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_threadLimit 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter._threadLimit')
  - [Function](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Function 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.Function')
  - [Inputs](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Inputs 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.Inputs')
  - [IsBusy](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsBusy 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.IsBusy')
  - [IsInputReady](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsInputReady 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.IsInputReady')
  - [IsOutputLock](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsOutputLock 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.IsOutputLock')
  - [Name](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Name 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.Name')
  - [Outputs](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Outputs 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.Outputs')
  - [ThreadLimit](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-ThreadLimit 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.ThreadLimit')
  - [ExecuteTask(taskId,launchTime,parameters,outParametersCount)](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-ExecuteTask-System-Guid,System-DateTime,System-Object[],System-Int32- 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.ExecuteTask(System.Guid,System.DateTime,System.Object[],System.Int32)')
  - [FinishExection(taskId)](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-FinishExection-System-Guid- 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.FinishExection(System.Guid)')
  - [GenerateNodeName()](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-GenerateNodeName 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.GenerateNodeName')
  - [TryExecute()](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-TryExecute 'Lidsvaldr.WorkflowComponents.Executer.NodeExecuter.TryExecute')
- [NodeExtensions](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions 'Lidsvaldr.WorkflowComponents.Arguments.NodeExtensions')
  - [Add(input,output)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,Lidsvaldr-WorkflowComponents-Arguments-NodeOutput- 'Lidsvaldr.WorkflowComponents.Arguments.NodeExtensions.Add(Lidsvaldr.WorkflowComponents.Arguments.NodeInput,Lidsvaldr.WorkflowComponents.Arguments.NodeOutput)')
  - [Add\`\`1(input,constant,exhaustible)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add``1-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,``0,System-Boolean- 'Lidsvaldr.WorkflowComponents.Arguments.NodeExtensions.Add``1(Lidsvaldr.WorkflowComponents.Arguments.NodeInput,``0,System.Boolean)')
  - [Add\`\`1(input,collection,exhaustible)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add``1-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,System-Collections-Generic-IEnumerable{``0},System-Boolean- 'Lidsvaldr.WorkflowComponents.Arguments.NodeExtensions.Add``1(Lidsvaldr.WorkflowComponents.Arguments.NodeInput,System.Collections.Generic.IEnumerable{``0},System.Boolean)')
  - [Terminate\`\`1(output)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Terminate``1-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput- 'Lidsvaldr.WorkflowComponents.Arguments.NodeExtensions.Terminate``1(Lidsvaldr.WorkflowComponents.Arguments.NodeOutput)')
  - [ToNode(d,threadLimit,name)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-ToNode-System-Delegate,System-Int32,System-String- 'Lidsvaldr.WorkflowComponents.Arguments.NodeExtensions.ToNode(System.Delegate,System.Int32,System.String)')
- [NodeInput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeInput 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput')
  - [#ctor(t)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-#ctor-System-Type- 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.#ctor(System.Type)')
  - [_capturedValue](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_capturedValue 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._capturedValue')
  - [_capturingValue](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_capturingValue 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._capturingValue')
  - [_eventOccurred](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_eventOccurred 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._eventOccurred')
  - [_lockGuard](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_lockGuard 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._lockGuard')
  - [_silenced](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_silenced 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._silenced')
  - [_sources](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_sources 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._sources')
  - [_type](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_type 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._type')
  - [_valueReady](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_valueReady 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput._valueReady')
  - [Silenced](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-Silenced 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.Silenced')
  - [ValueReady](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ValueReady 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.ValueReady')
  - [ValueType](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ValueType 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.ValueType')
  - [ActivateEvent()](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ActivateEvent 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.ActivateEvent')
  - [AddSource(source)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-AddSource-Lidsvaldr-WorkflowComponents-IValueSource- 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.AddSource(Lidsvaldr.WorkflowComponents.IValueSource)')
  - [RemoveSource(source)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-RemoveSource-Lidsvaldr-WorkflowComponents-IValueSource- 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.RemoveSource(Lidsvaldr.WorkflowComponents.IValueSource)')
  - [TryCaptureValue(source)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-TryCaptureValue-Lidsvaldr-WorkflowComponents-IValueSource- 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.TryCaptureValue(Lidsvaldr.WorkflowComponents.IValueSource)')
  - [TryTakeValue(value)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-TryTakeValue-System-Object@- 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput.TryTakeValue(System.Object@)')
- [NodeOutput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput')
  - [#ctor(valueType,exclusiveMode,size)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-#ctor-System-Type,System-Boolean,System-Int32- 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.#ctor(System.Type,System.Boolean,System.Int32)')
  - [_exclusiveModeEnabled](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_exclusiveModeEnabled 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput._exclusiveModeEnabled')
  - [_globalSource](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_globalSource 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput._globalSource')
  - [_lockGuard](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_lockGuard 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput._lockGuard')
  - [_queueSize](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_queueSize 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput._queueSize')
  - [_sources](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_sources 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput._sources')
  - [_valueType](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_valueType 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput._valueType')
  - [DiscardIfLocked](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-DiscardIfLocked 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.DiscardIfLocked')
  - [ExclusiveModeEnabled](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-ExclusiveModeEnabled 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.ExclusiveModeEnabled')
  - [IsLocked](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-IsLocked 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.IsLocked')
  - [QueueSize](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-QueueSize 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.QueueSize')
  - [ValueType](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-ValueType 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.ValueType')
  - [InitQueues(size)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-InitQueues-System-Int32- 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.InitQueues(System.Int32)')
  - [TakeValueSource()](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-TakeValueSource 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.TakeValueSource')
  - [TryPush(value)](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-TryPush-System-Object- 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput.TryPush(System.Object)')
- [NotifyingQueue\`1](#T-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1')
  - [#ctor(maxSize)](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-#ctor-System-Int32- 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1.#ctor(System.Int32)')
  - [_lockGuard](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_lockGuard 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1._lockGuard')
  - [_queue](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_queue 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1._queue')
  - [_queueLocked](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_queueLocked 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1._queueLocked')
  - [_size](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_size 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1._size')
  - [IsLocked](#P-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-IsLocked 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1.IsLocked')
  - [MaxSize](#P-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-MaxSize 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1.MaxSize')
  - [Empty()](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-Empty 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1.Empty')
  - [TryDequeue(value)](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-TryDequeue-`0@- 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1.TryDequeue(`0@)')
  - [TryEnqueue(value)](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-TryEnqueue-`0- 'Lidsvaldr.WorkflowComponents.Utility.NotifyingQueue`1.TryEnqueue(`0)')
- [OutputSource](#T-Lidsvaldr-WorkflowComponents-Arguments-OutputSource 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource')
  - [_queue](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-_queue 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource._queue')
  - [_valueType](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-_valueType 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource._valueType')
  - [IsExhausted](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsExhausted 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.IsExhausted')
  - [IsLocked](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsLocked 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.IsLocked')
  - [IsValueReady](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsValueReady 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.IsValueReady')
  - [Queue](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-Queue 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.Queue')
  - [ValueType](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-ValueType 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.ValueType')
  - [Pull(value)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-Pull-System-Object@- 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.Pull(System.Object@)')
  - [QueueUnlocked()](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-QueueUnlocked 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.QueueUnlocked')
  - [ValueEnqueued()](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-ValueEnqueued 'Lidsvaldr.WorkflowComponents.Arguments.OutputSource.ValueEnqueued')
- [OutputTerminator\`1](#T-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1')
  - [_lockGuard](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_lockGuard 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1._lockGuard')
  - [_results](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_results 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1._results')
  - [_sources](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_sources 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1._sources')
  - [Add(output)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Add-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput- 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.Add(Lidsvaldr.WorkflowComponents.Arguments.NodeOutput)')
  - [DecrementCounters()](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-DecrementCounters 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.DecrementCounters')
  - [Exceptions()](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Exceptions 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.Exceptions')
  - [GenericWaitForResults(resultsCount,waitFunction)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-GenericWaitForResults-System-Int32,System-Action{System-Func{System-Int32}}- 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.GenericWaitForResults(System.Int32,System.Action{System.Func{System.Int32}})')
  - [RegisterException(e)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-RegisterException-System-Exception- 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.RegisterException(System.Exception)')
  - [Results()](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Results 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.Results')
  - [TryTakeValue(source)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-TryTakeValue-Lidsvaldr-WorkflowComponents-IValueSource- 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.TryTakeValue(Lidsvaldr.WorkflowComponents.IValueSource)')
  - [WaitForResults(resultsCount)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32- 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.WaitForResults(System.Int32)')
  - [WaitForResults(resultsCount,timeout)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32,System-TimeSpan- 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.WaitForResults(System.Int32,System.TimeSpan)')
  - [WaitForResults(resultsCount,millisecondsTimeout)](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32,System-Int32- 'Lidsvaldr.WorkflowComponents.Arguments.OutputTerminator`1.WaitForResults(System.Int32,System.Int32)')
- [QueueSizes](#T-Lidsvaldr-WorkflowComponents-Utility-QueueSizes 'Lidsvaldr.WorkflowComponents.Utility.QueueSizes')

<a name='assembly'></a>
# Lidsvaldr.WorkflowComponents [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1'></a>
## AbstractValueSource\`1 [#](#T-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Abstracts

##### Summary

Represents an abstract class for input source entity.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of source value. |

<a name='P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Exhaustible'></a>
### Exhaustible `property` [#](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Exhaustible 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures whether source will be exhaustible.

<a name='P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-IsExhausted'></a>
### IsExhausted `property` [#](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-IsExhausted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is exhausted.

<a name='P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-IsValueReady'></a>
### IsValueReady `property` [#](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-IsValueReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is ready to be pulled.

<a name='P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Lidsvaldr#WorkflowComponents#IValueSource#ValueType'></a>
### Lidsvaldr#WorkflowComponents#IValueSource#ValueType `property` [#](#P-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Lidsvaldr#WorkflowComponents#IValueSource#ValueType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of source value.

<a name='M-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Pull-`0@-'></a>
### Pull(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Abstracts-AbstractValueSource`1-Pull-`0@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to get value and return success status.

##### Returns

True if value was successfully extracted or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0@](#T-`0@ '`0@') | Output parameter for pulled value. |

<a name='T-Lidsvaldr-WorkflowComponents-ComponentsResources'></a>
## ComponentsResources [#](#T-Lidsvaldr-WorkflowComponents-ComponentsResources 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents

##### Summary

A strongly-typed resource class, for looking up localized strings, etc.

<a name='P-Lidsvaldr-WorkflowComponents-ComponentsResources-Culture'></a>
### Culture `property` [#](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-Culture 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Overrides the current thread's CurrentUICulture property for all resource lookups using this strongly typed resource class.

<a name='P-Lidsvaldr-WorkflowComponents-ComponentsResources-ExecutionException'></a>
### ExecutionException `property` [#](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-ExecutionException 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Looks up a localized string similar to An exception was thrown during node execution. See inner exception for details.

<a name='P-Lidsvaldr-WorkflowComponents-ComponentsResources-InputTypeMismatch'></a>
### InputTypeMismatch `property` [#](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-InputTypeMismatch 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Looks up a localized string similar to Value source type does not match the input's type.

<a name='P-Lidsvaldr-WorkflowComponents-ComponentsResources-InvalidInputDelegate'></a>
### InvalidInputDelegate `property` [#](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-InvalidInputDelegate 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Looks up a localized string similar to Function should has at least one input parameter.

<a name='P-Lidsvaldr-WorkflowComponents-ComponentsResources-ResourceManager'></a>
### ResourceManager `property` [#](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-ResourceManager 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns the cached ResourceManager instance used by this class.

<a name='P-Lidsvaldr-WorkflowComponents-ComponentsResources-ThreadLimitMustBePositive'></a>
### ThreadLimitMustBePositive `property` [#](#P-Lidsvaldr-WorkflowComponents-ComponentsResources-ThreadLimitMustBePositive 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Looks up a localized string similar to Thread limit must be positive.

<a name='T-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1'></a>
## ConstSource\`1 [#](#T-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Arguments

##### Summary

Input source entity that contains constant value.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of value. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-#ctor-`0,System-Boolean-'></a>
### #ctor(value,exhaustible) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-#ctor-`0,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0](#T-`0 '`0') | Source value. |
| exhaustible | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Configures whether source will be exhaustible. |

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_exhausted'></a>
### _exhausted `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_exhausted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is exhaused.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_exhaustible'></a>
### _exhaustible `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_exhaustible 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source will be exhaustible.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_value'></a>
### _value `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-_value 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Source value.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-Exhaustible'></a>
### Exhaustible `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-Exhaustible 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures whether source will be exhaustible.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-IsExhausted'></a>
### IsExhausted `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-IsExhausted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is exhaused.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-IsValueReady'></a>
### IsValueReady `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-IsValueReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is ready to be pulled.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-Pull-`0@-'></a>
### Pull(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-ConstSource`1-Pull-`0@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to get value and return success status. Notifies if next value is ready.

##### Returns

True if value was successfully extracted or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0@](#T-`0@ '`0@') | Output parameter for pulled value. |

<a name='T-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1'></a>
## EnumerableSource\`1 [#](#T-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Arguments

##### Summary

Input source entity that contains enumerable value.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of collection element. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-#ctor-System-Collections-Generic-IEnumerable{`0},System-Boolean-'></a>
### #ctor(enumerable,exhaustible) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-#ctor-System-Collections-Generic-IEnumerable{`0},System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| enumerable | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | Enumerable source value. |
| exhaustible | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Configures whether source will be exhaustible. |

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_enumerator'></a>
### _enumerator `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_enumerator 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Source value enumerator.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_exhausted'></a>
### _exhausted `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_exhausted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is exhaused.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_exhaustible'></a>
### _exhaustible `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_exhaustible 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source will be exhaustible.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_hasNext'></a>
### _hasNext `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-_hasNext 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value enumerator has next value.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-Exhaustible'></a>
### Exhaustible `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-Exhaustible 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures whether source will be exhaustible.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-IsExhausted'></a>
### IsExhausted `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-IsExhausted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is exhaused.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-IsValueReady'></a>
### IsValueReady `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-IsValueReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is ready to be pulled.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-Pull-`0@-'></a>
### Pull(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-EnumerableSource`1-Pull-`0@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to get value from collection and return success status. Notifies if next value is ready. Resets enumerator if source is inexhaustible and last element of collection is already reached.

##### Returns

True if value was successfully extracted or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0@](#T-`0@ '`0@') | Output parameter for pulled value. |

<a name='T-Lidsvaldr-WorkflowComponents-Utility-ExecutionException'></a>
## ExecutionException [#](#T-Lidsvaldr-WorkflowComponents-Utility-ExecutionException 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Utility

##### Summary

Represents a custom exception which occuring while node function execution.

<a name='M-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-#ctor-System-String,System-Object[],System-Exception-'></a>
### #ctor(source,args,inner) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-#ctor-System-String,System-Object[],System-Exception- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Name of source node. |
| args | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | Arguments which was passed to the node function |
| inner | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | Inner exception. |

<a name='F-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-_args'></a>
### _args `constants` [#](#F-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-_args 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Arguments which was passed to the node function.

<a name='F-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-_sourceName'></a>
### _sourceName `constants` [#](#F-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-_sourceName 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Source node name.

<a name='P-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-ExecutionArguments'></a>
### ExecutionArguments `property` [#](#P-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-ExecutionArguments 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Arguments which was passed to the node function.

<a name='P-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-SourceName'></a>
### SourceName `property` [#](#P-Lidsvaldr-WorkflowComponents-Utility-ExecutionException-SourceName 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Source node name.

<a name='T-Lidsvaldr-WorkflowComponents-IValueSource'></a>
## IValueSource [#](#T-Lidsvaldr-WorkflowComponents-IValueSource 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents

##### Summary

Represents a base interface for input source entity.

<a name='P-Lidsvaldr-WorkflowComponents-IValueSource-IsExhausted'></a>
### IsExhausted `property` [#](#P-Lidsvaldr-WorkflowComponents-IValueSource-IsExhausted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is exhaused.

<a name='P-Lidsvaldr-WorkflowComponents-IValueSource-IsValueReady'></a>
### IsValueReady `property` [#](#P-Lidsvaldr-WorkflowComponents-IValueSource-IsValueReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is ready to be pulled.

<a name='P-Lidsvaldr-WorkflowComponents-IValueSource-ValueType'></a>
### ValueType `property` [#](#P-Lidsvaldr-WorkflowComponents-IValueSource-ValueType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of source value.

<a name='M-Lidsvaldr-WorkflowComponents-IValueSource-Pull-System-Object@-'></a>
### Pull(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-IValueSource-Pull-System-Object@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to get value and return success status.

##### Returns

True if value was successfully extracted or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Object@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object@ 'System.Object@') | Output parameter for pulled value. |

<a name='T-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1'></a>
## NodeArgumentArray\`1 [#](#T-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Utility

##### Summary

Class for encapsulation of node argument array.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of collection element. |

<a name='M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-#ctor-`0[]-'></a>
### #ctor(array) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-#ctor-`0[]- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [\`0[]](#T-`0[] '`0[]') | Array of node arguments. |

<a name='F-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-_array'></a>
### _array `constants` [#](#F-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-_array 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Array of node arguments.

<a name='P-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-Item-System-Int32-'></a>
### Item `property` [#](#P-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-Item-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indexer overloading.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Array element index. |

<a name='P-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-Length'></a>
### Length `property` [#](#P-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-Length 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Length of node arguments array.

<a name='M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-GetEnumerator'></a>
### GetEnumerator() `method` [#](#M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-GetEnumerator 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets typed enumerator of node argument array.

##### Returns

Typed enumerator of node argument array.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-System#Collections#IEnumerable#GetEnumerator'></a>
### System#Collections#IEnumerable#GetEnumerator() `method` [#](#M-Lidsvaldr-WorkflowComponents-Utility-NodeArgumentArray`1-System#Collections#IEnumerable#GetEnumerator 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets enumerator of node argument array.

##### Returns

Enumerator of node arguments array.

##### Parameters

This method has no parameters.

<a name='T-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter'></a>
## NodeExecuter [#](#T-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Executer

##### Summary

Represents a node entity. Node has a number of inputs and outputs and can execute some function when inputs and outputs are ready for it.

<a name='M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-#ctor-System-Delegate,System-Int32,System-String-'></a>
### #ctor(d,threadLimit,name) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-#ctor-System-Delegate,System-Int32,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor. Initializes inputs and outputs depending on the specified delegate.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| d | [System.Delegate](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Delegate 'System.Delegate') | Delegate that refers to function which node should execute. |
| threadLimit | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Max thread count. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Node name. |

<a name='F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_activeTasks'></a>
### _activeTasks `constants` [#](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_activeTasks 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Dictionary for tracking active tasks execution.

<a name='F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_inputs'></a>
### _inputs `constants` [#](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_inputs 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Collection of node inputs.

<a name='F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_lockGuard'></a>
### _lockGuard `constants` [#](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_lockGuard 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Mutex.

<a name='F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_outputs'></a>
### _outputs `constants` [#](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_outputs 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Collection of node outputs.

<a name='F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_threadLimit'></a>
### _threadLimit `constants` [#](#F-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-_threadLimit 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Max number of threads which current node can run at the same time.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Function'></a>
### Function `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Function 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Delegate that refers to function which node should execute.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Inputs'></a>
### Inputs `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Inputs 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures node inputs.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsBusy'></a>
### IsBusy `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsBusy 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates if the max number of threads are already runs by current node.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsInputReady'></a>
### IsInputReady `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsInputReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether all node inputs are ready to give value.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsOutputLock'></a>
### IsOutputLock `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-IsOutputLock 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether all node outputs are ready to take value.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Name'></a>
### Name `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Name 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Name of current node.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Outputs'></a>
### Outputs `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-Outputs 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures node outputs.

<a name='P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-ThreadLimit'></a>
### ThreadLimit `property` [#](#P-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-ThreadLimit 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures max number of threads which current node can run at the same time.

<a name='M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-ExecuteTask-System-Guid,System-DateTime,System-Object[],System-Int32-'></a>
### ExecuteTask(taskId,launchTime,parameters,outParametersCount) `method` [#](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-ExecuteTask-System-Guid,System-DateTime,System-Object[],System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Executes node function and gives obtained values to node outputs.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | Id of executing task. |
| launchTime | [System.DateTime](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.DateTime 'System.DateTime') | Time when task was started to sort tasks. |
| parameters | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | Input values. |
| outParametersCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Number of output values. |

<a name='M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-FinishExection-System-Guid-'></a>
### FinishExection(taskId) `method` [#](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-FinishExection-System-Guid- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes task from tracking list and invokes task's all callbacks.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | >Id of task. |

<a name='M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-GenerateNodeName'></a>
### GenerateNodeName() `method` [#](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-GenerateNodeName 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Generates new name for current node depending on inputs and outputs types.

##### Returns

Node name.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-TryExecute'></a>
### TryExecute() `method` [#](#M-Lidsvaldr-WorkflowComponents-Executer-NodeExecuter-TryExecute 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to run new thread, execute task and returns success status.

##### Returns

True if thread was successfully run or false otherwise.

##### Parameters

This method has no parameters.

<a name='T-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions'></a>
## NodeExtensions [#](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Arguments

##### Summary

Implements an extension methods for NodeInput and NodeOutput entities.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-'></a>
### Add(input,output) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,Lidsvaldr-WorkflowComponents-Arguments-NodeOutput- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Links NodeInput and NodeOutput entities by adding output source from specified output entity to list of input sources for specified input entity.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [Lidsvaldr.WorkflowComponents.Arguments.NodeInput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeInput 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput') | Node input entity. |
| output | [Lidsvaldr.WorkflowComponents.Arguments.NodeOutput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput') | Node output entity. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add``1-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,``0,System-Boolean-'></a>
### Add\`\`1(input,constant,exhaustible) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add``1-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,``0,System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Adds new constant input source to list of input sources for specified input entity.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [Lidsvaldr.WorkflowComponents.Arguments.NodeInput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeInput 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput') | Node input entity. |
| constant | [\`\`0](#T-``0 '``0') | Value of constant. |
| exhaustible | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Configures whether source will be exhaustible. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of constant value. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add``1-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,System-Collections-Generic-IEnumerable{``0},System-Boolean-'></a>
### Add\`\`1(input,collection,exhaustible) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Add``1-Lidsvaldr-WorkflowComponents-Arguments-NodeInput,System-Collections-Generic-IEnumerable{``0},System-Boolean- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Adds new enumerable input source to list of input sources for specified input entity.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| input | [Lidsvaldr.WorkflowComponents.Arguments.NodeInput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeInput 'Lidsvaldr.WorkflowComponents.Arguments.NodeInput') | Node input entity. |
| collection | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | Value of collection. |
| exhaustible | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Configures whether source will be exhaustible. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of collection element. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Terminate``1-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-'></a>
### Terminate\`\`1(output) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-Terminate``1-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates new entity to extraction output values from specified node output.

##### Returns

Output terminator configured with specified output.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| output | [Lidsvaldr.WorkflowComponents.Arguments.NodeOutput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput') | Node output entity. |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of output value. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-ToNode-System-Delegate,System-Int32,System-String-'></a>
### ToNode(d,threadLimit,name) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeExtensions-ToNode-System-Delegate,System-Int32,System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates new node entity directly from delegate.

##### Returns

Node entity configured with specified function.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| d | [System.Delegate](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Delegate 'System.Delegate') | Delegate that refers to function which node should execute. |
| threadLimit | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Max thread count for new node. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Node name. |

<a name='T-Lidsvaldr-WorkflowComponents-Arguments-NodeInput'></a>
## NodeInput [#](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeInput 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Arguments

##### Summary

Represents an input entity for node entity.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-#ctor-System-Type-'></a>
### #ctor(t) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-#ctor-System-Type- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| t | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | Type of input value. |

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_capturedValue'></a>
### _capturedValue `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_capturedValue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Represents current input value.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_capturingValue'></a>
### _capturingValue `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_capturingValue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether current entity is trying to capture source value at that moment.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_eventOccurred'></a>
### _eventOccurred `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_eventOccurred 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether ValueCaptured event occurred. Used for silenced mode.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_lockGuard'></a>
### _lockGuard `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_lockGuard 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Mutex.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_silenced'></a>
### _silenced `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_silenced 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether current entity will raised events.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_sources'></a>
### _sources `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_sources 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Value source list.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_type'></a>
### _type `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_type 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of input value.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_valueReady'></a>
### _valueReady `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-_valueReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures whether input value is ready.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-Silenced'></a>
### Silenced `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-Silenced 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures whether current entity will raised events.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ValueReady'></a>
### ValueReady `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ValueReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether input value is ready.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ValueType'></a>
### ValueType `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ValueType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of input value.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ActivateEvent'></a>
### ActivateEvent() `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-ActivateEvent 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Raises ValueCaptured event.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-AddSource-Lidsvaldr-WorkflowComponents-IValueSource-'></a>
### AddSource(source) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-AddSource-Lidsvaldr-WorkflowComponents-IValueSource- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Adds specified source to list of sources for current input entity.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [Lidsvaldr.WorkflowComponents.IValueSource](#T-Lidsvaldr-WorkflowComponents-IValueSource 'Lidsvaldr.WorkflowComponents.IValueSource') | Value source entity. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-RemoveSource-Lidsvaldr-WorkflowComponents-IValueSource-'></a>
### RemoveSource(source) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-RemoveSource-Lidsvaldr-WorkflowComponents-IValueSource- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Removes specified source from list of sources for current input entity.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [Lidsvaldr.WorkflowComponents.IValueSource](#T-Lidsvaldr-WorkflowComponents-IValueSource 'Lidsvaldr.WorkflowComponents.IValueSource') | Source to remove. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-TryCaptureValue-Lidsvaldr-WorkflowComponents-IValueSource-'></a>
### TryCaptureValue(source) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-TryCaptureValue-Lidsvaldr-WorkflowComponents-IValueSource- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to capture value from specified source in a thread-safety way.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [Lidsvaldr.WorkflowComponents.IValueSource](#T-Lidsvaldr-WorkflowComponents-IValueSource 'Lidsvaldr.WorkflowComponents.IValueSource') | Source to value capture. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-TryTakeValue-System-Object@-'></a>
### TryTakeValue(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeInput-TryTakeValue-System-Object@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to take value from one of ready sources and returns success status.

##### Returns

True if value was ready or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Object@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object@ 'System.Object@') | Output parameter for value. |

<a name='T-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput'></a>
## NodeOutput [#](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Arguments

##### Summary

Represents an output entity for node entity.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-#ctor-System-Type,System-Boolean,System-Int32-'></a>
### #ctor(valueType,exclusiveMode,size) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-#ctor-System-Type,System-Boolean,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| valueType | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | Type of output value. |
| exclusiveMode | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Indicates whether node output can give value to only one consumer or many consumers. |
| size | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Max size of source(s) queue. |

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_exclusiveModeEnabled'></a>
### _exclusiveModeEnabled `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_exclusiveModeEnabled 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether node output can give value to only one consumer or many consumers.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_globalSource'></a>
### _globalSource `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_globalSource 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Value source. Used for exclusive mode.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_lockGuard'></a>
### _lockGuard `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_lockGuard 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Mutex.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_queueSize'></a>
### _queueSize `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_queueSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Max queue size for source(s) queues.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_sources'></a>
### _sources `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_sources 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Value source set. Used for non-exclusive mode.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_valueType'></a>
### _valueType `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-_valueType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of output value.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-DiscardIfLocked'></a>
### DiscardIfLocked `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-DiscardIfLocked 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures whether node should discard attempts to push value if output is locked or should wait until unlocking and try to push value again.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-ExclusiveModeEnabled'></a>
### ExclusiveModeEnabled `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-ExclusiveModeEnabled 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures whether node output can give value to only one consumer or many consumers.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-IsLocked'></a>
### IsLocked `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-IsLocked 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether current output is locked.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-QueueSize'></a>
### QueueSize `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-QueueSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Configures output source(s) queue size.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-ValueType'></a>
### ValueType `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-ValueType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of output value.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-InitQueues-System-Int32-'></a>
### InitQueues(size) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-InitQueues-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initializes queues with specified size for all sources.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| size | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Max queue size. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-TakeValueSource'></a>
### TakeValueSource() `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-TakeValueSource 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to get output value source from current entity.

##### Returns

New output source with the same queue as in current entity in exclusive mode or with new queue in non-exclusive mode.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-TryPush-System-Object-'></a>
### TryPush(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-TryPush-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to push value to output source(s) queue and returns success status.

##### Returns

True if value was successfully pushed or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | Value to push. |

<a name='T-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1'></a>
## NotifyingQueue\`1 [#](#T-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Utility

##### Summary

Represents queue with fixed max size and ability to notify of state changing.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Type of queue element. |

<a name='M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-#ctor-System-Int32-'></a>
### #ctor(maxSize) `constructor` [#](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-#ctor-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Class constructor. Sets necessary fields and initialize queue.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| maxSize | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Max queue size. |

<a name='F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_lockGuard'></a>
### _lockGuard `constants` [#](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_lockGuard 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Mutex.

<a name='F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_queue'></a>
### _queue `constants` [#](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_queue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Queue of elements.

<a name='F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_queueLocked'></a>
### _queueLocked `constants` [#](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_queueLocked 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Used to specify when the queue reaches its maximum size and is blocked.

<a name='F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_size'></a>
### _size `constants` [#](#F-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-_size 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Max queue size.

<a name='P-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-IsLocked'></a>
### IsLocked `property` [#](#P-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-IsLocked 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether queue is locked on not.

<a name='P-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-MaxSize'></a>
### MaxSize `property` [#](#P-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-MaxSize 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Max queue size. Allows to configure max size.

<a name='M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-Empty'></a>
### Empty() `method` [#](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-Empty 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns whether queue is empty.

##### Returns

True if queue is empty or false otherwise.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-TryDequeue-`0@-'></a>
### TryDequeue(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-TryDequeue-`0@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to dequeue value and returns success status. Unlocks the queue after element dequeue if the queue size became less than maximum size.

##### Returns

True if value was successfully dequeued or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0@](#T-`0@ '`0@') | Output parameter for dequeued value. |

<a name='M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-TryEnqueue-`0-'></a>
### TryEnqueue(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Utility-NotifyingQueue`1-TryEnqueue-`0- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to enqueue new value and returns success status. Locks the queue after adding a new element if the queue reaches its maximum size.

##### Returns

True if value was successfully enqueue or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`0](#T-`0 '`0') | Value to enqueue. |

<a name='T-Lidsvaldr-WorkflowComponents-Arguments-OutputSource'></a>
## OutputSource [#](#T-Lidsvaldr-WorkflowComponents-Arguments-OutputSource 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Arguments

##### Summary

Output source entity.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-_queue'></a>
### _queue `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-_queue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Queue of output values.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-_valueType'></a>
### _valueType `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-_valueType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of source value.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsExhausted'></a>
### IsExhausted `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsExhausted 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is exhaused.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsLocked'></a>
### IsLocked `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsLocked 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source is locked on not.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsValueReady'></a>
### IsValueReady `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-IsValueReady 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether source value is ready to be pulled.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-Queue'></a>
### Queue `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-Queue 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Queue of output values. Configures event handlers for queue.

<a name='P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-ValueType'></a>
### ValueType `property` [#](#P-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-ValueType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Type of source value.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-Pull-System-Object@-'></a>
### Pull(value) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-Pull-System-Object@- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to get value and return success status.

##### Returns

True if value was successfully extracted or false otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.Object@](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object@ 'System.Object@') | Output parameter for pulled value. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-QueueUnlocked'></a>
### QueueUnlocked() `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-QueueUnlocked 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Event handler method for QueueUnlocked event fired by inner queue.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-ValueEnqueued'></a>
### ValueEnqueued() `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputSource-ValueEnqueued 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Event handler method for ValueEnqueued event fired by inner queue.

##### Parameters

This method has no parameters.

<a name='T-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1'></a>
## OutputTerminator\`1 [#](#T-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Arguments

##### Summary

Entity for extraction output value from node. All operations of the terminator are synchronized with internal lock object.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | Output value type. |

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_lockGuard'></a>
### _lockGuard `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_lockGuard 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Mutex.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_results'></a>
### _results `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_results 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Collection of extracted results.

<a name='F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_sources'></a>
### _sources `constants` [#](#F-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-_sources 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Value sources.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Add-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput-'></a>
### Add(output) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Add-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Connects specified node output to current terminator.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| output | [Lidsvaldr.WorkflowComponents.Arguments.NodeOutput](#T-Lidsvaldr-WorkflowComponents-Arguments-NodeOutput 'Lidsvaldr.WorkflowComponents.Arguments.NodeOutput') | Output entity of node. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-DecrementCounters'></a>
### DecrementCounters() `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-DecrementCounters 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Decrements registered all wait counters

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Exceptions'></a>
### Exceptions() `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Exceptions 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1') with exceptions, occuring during the execution of output's node. Note: terminator methods will be locked until the enumeration ends.

##### Returns

Collection of termitaror results.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-GenericWaitForResults-System-Int32,System-Action{System-Func{System-Int32}}-'></a>
### GenericWaitForResults(resultsCount,waitFunction) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-GenericWaitForResults-System-Int32,System-Action{System-Func{System-Int32}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Waits until specified amount of outputs or exceptions is collected. Uses specified wait function.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultsCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of produced results to be waited |
| waitFunction | [System.Action{System.Func{System.Int32}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{System.Func{System.Int32}}') | Function which determines how wait will be performed |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-RegisterException-System-Exception-'></a>
### RegisterException(e) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-RegisterException-System-Exception- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Adds an exception to error list.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | Exception to be added |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Results'></a>
### Results() `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-Results 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1') with collected results. Note: terminator methods will be locked until the enumeration ends.

##### Returns

Collection of termitaror results.

##### Parameters

This method has no parameters.

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-TryTakeValue-Lidsvaldr-WorkflowComponents-IValueSource-'></a>
### TryTakeValue(source) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-TryTakeValue-Lidsvaldr-WorkflowComponents-IValueSource- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets all available values from source and push them to results.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [Lidsvaldr.WorkflowComponents.IValueSource](#T-Lidsvaldr-WorkflowComponents-IValueSource 'Lidsvaldr.WorkflowComponents.IValueSource') | Node output source. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32-'></a>
### WaitForResults(resultsCount) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Waits until specified amount of outputs or exceptions is collected.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultsCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of produced results to be waited |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32,System-TimeSpan-'></a>
### WaitForResults(resultsCount,timeout) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32,System-TimeSpan- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Waits until specified amount of outputs/exceptions is collected. If specified time-out interval elapses, returns before the results count is reached.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultsCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of produced results to be waited. |
| timeout | [System.TimeSpan](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.TimeSpan 'System.TimeSpan') | A TimeSpan representing the amount of time to wait before the return. |

<a name='M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32,System-Int32-'></a>
### WaitForResults(resultsCount,millisecondsTimeout) `method` [#](#M-Lidsvaldr-WorkflowComponents-Arguments-OutputTerminator`1-WaitForResults-System-Int32,System-Int32- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Waits until specified amount of outputs/exceptions is collected. If specified time-out interval elapses, returns before the results count is reached.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultsCount | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Amount of produced results to be waited. |
| millisecondsTimeout | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of milliseconds to wait before the return |

<a name='T-Lidsvaldr-WorkflowComponents-Utility-QueueSizes'></a>
## QueueSizes [#](#T-Lidsvaldr-WorkflowComponents-Utility-QueueSizes 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Lidsvaldr.WorkflowComponents.Utility

##### Summary

Represents set of constants for configuring NotifyingQueue size.
