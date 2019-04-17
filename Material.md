npm i --save @angular/material @angular/cdk

npm install --save @angular/animations

npm i --save hammerjs

import 'hammerjs'; (dans main.ts ; avant le if)

import { BrowserAnimationsModule } from '@angular/platform-browser/animations'; (dans app module)

BrowserAnimationsModule, (ajout dans import)

Créer material.ts dans app

import { MatButtonModule, MatCheckboxModule } from '@angular/material';
import { NgModule } from '@angular/core';

@NgModule({
imports: [MatButtonModule, MatCheckboxModule],
exports: [MatButtonModule, MatCheckboxModule],
})
export class MaterialModule { }
---

import { MaterialModule } from './material'; (dans app module)

MaterialModule (dans import)

@import "~@angular/material/prebuilt-themes/indigo-pink.css"; (dans style.css)

<link href="https://fonts.googleapis.com/icon?family=Material+Icons"
rel="stylesheet"> (dans index)

<div class="example-button-row">
<button mat-raised-button>Basic</button>
<button mat-raised-button color="primary">Primary</button>
<button mat-raised-button color="accent">Accent</button>
<button mat-raised-button color="warn">Warn</button>
<button mat-raised-button disabled>Disabled</button>
<a mat-raised-button routerLink=".">Link</a>
</div>

(dans un template)

