import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  items = []; // tu array de elementos
  filteredItems = []; // elementos filtrados
  searchQuery: string = ''; // consulta de búsqueda
  filterOption: string = ''; // opción de filtro
  page: number = 1; // la página inicial
  pageSize: number = 10; // elementos por página
  totalPages: number;

  constructor() {
    // Inicializa tus datos aquí, por ejemplo:
    for (let i = 1; i <= 100; i++) {
      this.items.push({ name: `Elemento ${i}`, account: `Cuenta ${i % 3}` });
    }
    this.filteredItems = this.items;
    this.totalPages = Math.ceil(this.filteredItems.length / this.pageSize);
  }

  get paginatedItems() {
    const startIndex = (this.page - 1) * this.pageSize;
    return this.filteredItems.slice(startIndex, startIndex + this.pageSize);
  }

  nextPage() {
    if (this.page < this.totalPages) {
      this.page++;
    }
  }

  previousPage() {
    if (this.page > 1) {
      this.page--;
    }
  }

  changePage(newPage: number) {
    if (newPage >= 1 && newPage <= this.totalPages) {
      this.page = newPage;
    }
  }

  searchItems() {
    this.filteredItems = this.items.filter(item =>
      item.name.toLowerCase().includes(this.searchQuery.toLowerCase())
    );
    this.applyFilter();
  }

  applyFilter() {
    if (this.filterOption) {
      this.filteredItems = this.filteredItems.filter(item =>
        item.account === this.filterOption
      );
    }
    this.totalPages = Math.ceil(this.filteredItems.length / this.pageSize);
    this.changePage(1);
  }
}