import React from 'react';
import ReactDOM from 'react-dom';
import { ConnectedRouter} from 'react-router-redux';
import { Provider } from 'react-redux';
import store, { history } from './store';
import {ThroughProvider} from 'react-through';
import './css/bootstrap-reset.css';
import './css/style.css'
import './css/main.css'
import './css/font-awesome.css';
import './css/clndr.css';
import './css/helpator.css';
import './css/UI.css';
import './ui/containers/Admin/Company.css';
import MainRoute from './ui/routes/UI';

ReactDOM.render(
    <Provider store={store}>
        <ThroughProvider>
        <ConnectedRouter basename={'/SBTNew'} history={history}>
            <MainRoute />
        </ConnectedRouter>
        </ThroughProvider>
    </Provider>
    , document.getElementById('root'));

