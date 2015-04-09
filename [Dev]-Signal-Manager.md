#introduction to the signal manager mechanism
Our plugin uses a lot of signals in very distinct situation. For instance, while browsing the doc in the doc table of the plugin GUI, we use a whole set of signals that are of absolutely no use for tracking or autosave feature.
We designed an abstraction mecanism that permit to group signals into logical groups. That way, activating/desactivating signals is very easy, and one can't forget to activate/desactivate a signal.

We implemented a signal manager trough 2 design pattern:
 - the singleton pattern : it guarantees that there is always one and only one signal manager, and that it can be accessed from everywhere
 - the abstract class pattern: It facilitate create new signals and adding it to a group of the signal manager

# Functionnalities
 * easily group signals, permit to activate/desactivate groups of signal safely
 * thread safe trough singleton
 * easy to acess from a nywhere trough singleton
 * design extensible
 * relatively efficient
 * easy to extend (customize) for other signals

# HowTo : Use SignalsManager [USER]

First retrieve a (unique) instance from SignalsManager:
    
    from signalsmanager import SignalsManager
    signals_manager = SignalsManager.instance()

A signal in our manager is identified by a pair of QObject and signal's signature

Then to add a signal (QObject+Signature), we can use:

* Generic method :
```python
SignalsManager.add(
	Object QT <class 'PyQt4.QtCore.QObject'>, 
	Signature du Signal <type 'str'>, 
	Slot pour gérer le signal <type 'function'>, 
	Nom du groupe pour la gestion de ce signal <type 'str'>, 
	Connection du signal ? <type 'bool'> = True)
```

-> Example:
```python
SignalsManager_manager.add(
	qt_dlg,	# QObject from GUI QDialog
	"currentIndexChanged (const QString &)",	# signature of Signal
	self.slot_currentIndexChanged,	# slot to connect
	"GUI")	# group name
```
					
* Specialized method for 'click' signal (use in QT GUI):
```python
SignalsManager.add_clicked(	
	QObject	<class 'PyQt4.QtCore.QObject'>,
	Slot	<type 'function'>,
	Group	<type 'str'>,
	Connection du signal ? <type 'bool'> = True)
```
* Specialized method for 'timeout' signal (used for QTimer):
```python
SignalsManager.add_timeout(	
	QObject	<class 'PyQt4.QtCore.QObject'>,
	Slot	<type 'function'>,
	Group	<type 'str'>,
	Connection du signal ? <type 'bool'> = True)
```

By default, signals are automatically connected (action 'connect')

Then we can execute differents actions on signals in SignalsManager.
Right now (current implementation) we can:
* connect/disconnect
* start/stop (work on QTimer)

For each action, we can perform the action on one single QObject+Signal, a group of signals,
or on all signals (presents in SignalsManager):
* ```python <action>( <class 'PyQt4.QtCore.QObject'>, [<type 'str'>, ...] )```
* ```python <action>_all( [...] )```
* ```python <action>_group( [...], group_name <type 'str')```

-> Example: 

```python self.signals_manager.disconnect_group("GUI")	# disconnect all signals in "GUI" group ```

#(advanced) relevant files for dev
 - to extend
   * `signalsmanager.py` : file to define actions and classes 
 - to tweak our signal manager model 
   * `singletons.py` : define a singleton class (inheritance mechanism is not used for the moment) 
   * `signalsmanagerAbstract.py` : Abstract class for signal manager  : abstract class for creation of signal manager. Defines base mechanism for signal handling, group handling. This methods are never directly used. 
   * `signalsmanagerImp.py` : This file implement the detail of each action for signals.

#(advanced) How to extend it
On transmet le qbobject, la signature du signal, le groupe (éventuellement) dans lequel placer le signal,
et on peut spécifier si on souhaite (ou non) connecter directement le signal à l'initialisation (i.e. rajout dans le signalmanager):

    def add(self, qobject, signal_signature, slot, s_group="all", b_connect_signal=True):
    ...

On spécialise le 'add' d'au dessus pour les signaux 'clicked' de l'interface GUI Qt:

    def add_clicked(self, qobject, slot, s_group="all"):
    ...

On spécialise le 'add' d'au dessus pour les signaux 'timeout' pour les QTimer (threads/process):

    def add_timeout(self, qobject, slot, s_group="all"):
    ...

#(very advanced) details about our design 