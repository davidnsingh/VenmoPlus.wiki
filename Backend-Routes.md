root to: 'static_pages#home'

namespace :api, defaults: {format: :json} do
 resources :users, only: [:create, :show]
end

resource :session, only: [:create, :destroy]

resources :friendships, only: [:create, :index, :show, :destroy]

resource :payments, only: [:create, :index, :update, :destroy]